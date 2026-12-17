pipeline {
  agent any
  tools { maven 'Maven3'; jdk 'JDK17' }
  environment { IMAGE = 'rathod69/second-ia' }
  stages {
    stage('Checkout') {
      steps { git branch: 'main', url: 'https://github.com/vvce24cseaiml0005-dot/second-IA.git' }
    }
    stage('Build & Test') {
      steps { bat 'mvn clean package' }
      post { always { junit 'target/surefire-reports/*.xml' } }
    }
    stage('SonarQube') {
      steps {
        withSonarQubeEnv('SonarQube') {
          bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:4.0.0.4121:sonar -Dsonar.projectKey=second-IA -Dsonar.projectName=second-IA'
        }
      }
    }
    stage('Docker Build') { steps { bat 'docker build -t %IMAGE%:latest .' } }
    stage('Docker Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
            usernameVariable: 'U', passwordVariable: 'P')]) {
          bat 'echo %P%| docker login -u %U% --password-stdin'
          bat 'docker push %IMAGE%:latest'
        }
      }
    }
  }
}