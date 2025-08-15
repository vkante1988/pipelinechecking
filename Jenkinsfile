pipeline {
    agent any
    tools {maven 'mymaven'}
    parameters {
        choice(name: 'Env', choices: ["Dev", "QA"])
    }
    stages {
        stage('Build Stage') {
            when {
                expression { params.Env == "Dev" }
            }
            steps {
                git 'https://github.com/Sonal0409/DevOpsCodeDemo.git'
                sh 'mvn compile'
            }
        }
        stage('Test Stage') {
            when {
                expression { params.Env == "QA" }
            }
            steps {
                git 'https://github.com/Sonal0409/DevOpsCodeDemo.git'
                sh 'mvn test'
            }
        }
    }
}
