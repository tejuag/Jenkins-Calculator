
pipeline {
    agent any

    environment {
        PYTHON = 'C:\\Users\\TEJASWINI AG\\AppData\\Local\\Programs\\Python\\Python314\\python.exe'
    }

    stages {
        stage('GitHub Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Python Version') {
            steps {
                bat '"%PYTHON%" --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'No external dependencies required'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'
                    withSonarQubeEnv('SonarQube') {
                        bat "\"${scannerHome}\\bin\\sonar-scanner.bat\""
                    }
                }
            }
        }
    }
}
