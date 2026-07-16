
pipeline {
 agent any
 stages {
  stage('Build'){steps{sh 'mvn -f customer-service/pom.xml test package'; sh 'mvn -f invoice-service/pom.xml test package'}}
 }
}
