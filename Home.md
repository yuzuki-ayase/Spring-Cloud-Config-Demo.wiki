

## Git-Based

Config files in Git repo, the yaml file will be like:
```yaml
server.port: 8888
spring.cloud.config.server.git:
  uri: https://github.com/caliburn1994/Spring-Cloud-Config-Demo
```

if config files are on the sub directory:

```yaml
server.port: 8888
spring.cloud.config.server.git:
  uri: https://github.com/caliburn1994/Spring-Cloud-Config-Demo
  search-paths: config
```