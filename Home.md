Welcome to the spend-wisely wiki!

prompt history
----

### 1

this is an empty repo, please create a fastapi web server with the python package manager uv
for the packages, it may need the aws sdk for bedrock access
for the code structures, there will be a folder for the api route and endpoint, service for the code logic, data for prompt template file and a csv data source file
for the web server, there is only a single `POST` method endpoint with the path `/api/v1/suggest` taking parameter '{"behaviour": "__long_text__"}'
then it will take the request input `__long_text__` along with prompt template and csv data source to call the aws bedrock for the analysis and suggestion

### 2

fix the error
```
ValueError: Unable to determine which files to ship inside the wheel using the following heuristics:
The most likely cause of this is that there is no directory that matches the name of your project (spend_wisely).
```

### 3

implement bedrock model with Nova Lite