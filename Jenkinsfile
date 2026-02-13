// Jenkinsfile - deploy Databricks asset bundle
pipeline {
    agent any

    // added environment variables (map Jenkins credentials by ID)
    environment {
        APP_ENV = "staging"
        GITHUB_TOKEN = credentials('github-token') // secret text credential
        DOCKER_REGISTRY = "my.registry.example.com"
    }

    parameters {
        string(name: 'ASSET_BUNDLE_PATH', defaultValue: 'bundle', description: 'Path to the asset bundle directory or archive')
        // Set DEPLOY_CMD to the actual CLI command you use to deploy your bundle.
        // Example: databricks deploy ./bundle  OR databricks workspace import_dir ./bundle /Repos/myrepo
        string(name: 'DEPLOY_CMD', defaultValue: 'databricks deploy ${ASSET_BUNDLE_PATH}', description: 'Shell command to run to deploy the asset bundle')
    }

    stages {
        stage('Authenticate') {
            steps {
                script {
                    // username/password credential (credential ID: docker-creds)
                    withCredentials([usernamePassword(credentialsId: 'docker-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                        // Linux agent
                        sh '''
                          echo "Logging in as $DOCKER_USER to $DOCKER_REGISTRY"
                          docker login -u "$DOCKER_USER" -p "$DOCKER_PASS" $DOCKER_REGISTRY
                        '''

                        // Windows agent (uncomment if using Windows node)
                        // bat 'echo Logging in as %DOCKER_USER% & docker login -u "%DOCKER_USER%" -p "%DOCKER_PASS%" %DOCKER_REGISTRY%'
                    }

                    // use GITHUB_TOKEN mapped above
                    sh 'echo "Using GITHUB_TOKEN length: ${#GITHUB_TOKEN}"'
                }
            }
        }

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Prepare CLI') {
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            python3 -m pip install --upgrade pip
                            python3 -m pip install --upgrade databricks-cli
                        '''
                    } else {
                        bat '''
                            python -m pip install --upgrade pip
                            python -m pip install --upgrade databricks-cli
                        '''
                    }
                }
            }
        }

        stage('Deploy to Databricks') {
            steps {
                // Provide two Jenkins String credentials:
                // - credentialsId 'databricks-host' -> value should be https://<your-workspace>
                // - credentialsId 'databricks-token' -> personal access token
                withCredentials([
                    string(credentialsId: 'databricks-host', variable: 'DATABRICKS_HOST'),
                    string(credentialsId: 'databricks-token', variable: 'DATABRICKS_TOKEN')
                ]) {
                    script {
                        if (isUnix()) {
                            sh """
                                export DATABRICKS_HOST="${env.DATABRICKS_HOST}"
                                export DATABRICKS_TOKEN="${env.DATABRICKS_TOKEN}"
                                ${params.DEPLOY_CMD}
                            """
                        } else {
                            bat """
                                set DATABRICKS_HOST=%DATABRICKS_HOST%
                                set DATABRICKS_TOKEN=%DATABRICKS_TOKEN%
                                ${params.DEPLOY_CMD}
                            """
                        }
                    }
                }
            }
        }

        stage('Build') {
            steps {
                sh 'echo "APP_ENV=$APP_ENV"'
            }
        }
    }

    post {
        always {
            echo "Finished deployment pipeline."
        }
    }
}