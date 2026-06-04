pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/teegalaravichandra-88/project1.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t food-app .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker stop food-app-container || true
                docker rm food-app-container || true
                docker run -d -p 80:80 --name food-app-container food-app
                '''
            }
        }
    }
}
