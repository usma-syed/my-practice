
pipeline {
    agent any

    stages {
        stage('clone') {
            steps {
                echo 'Git cloning stage'
                git branch: 'main',
                    url: 'https://github.com/usma-syed/my-practice.git'
            }
        }

        stage('build') {
            steps {
                echo 'Maven build stage'
                sh 'mvn clean install'
            }
        }

        stage('deploy') {
            steps {
                echo 'Tomcat deploy stage'
                deploy adapters: [
                    tomcat9(
                        alternativeDeploymentContext: '',
                        credentialsId: 'tomcat',
                        path: '',
                        url: 'http://34.207.60.136:8080'
                    )
                ],
                contextPath: 'mypage',
                war: '**/*.war'
            }
        }
    }
}
