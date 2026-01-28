pipeline {
    agent any
    tools {
        maven 'maven'
    }
    
    stages {
        stage('git') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
}
