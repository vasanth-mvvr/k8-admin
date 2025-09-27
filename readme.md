# **So to give the rbac**
First we need to give aws authentication in the eksctl 
To check aws-auth the command is
```
kubectl get configmap aws-auth -n kube-system
```
To get full info
```
kubectl get configmap aws-auth -n kube-system -o yaml
```
To check weather user is created create a instance and check using the below command
```
aws eks update-kubeconfig --region us-east-1 --name expense-1
```

To check caller identity
```
aws sts get-caller-identity
```