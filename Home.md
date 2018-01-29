Welcome to the HarvesterStandalone wiki!
***
## What HarvesterStandalone is?
HarvesterStandalone is a simple java implemented cmd based utility used for harvesting LO metadata from oai-pmh endpoints.
***
## Requirements
The latest jdk should be installed from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
***
## How it works

Edit the following attributes in the configure.properties file:

`harvester.incremental=true|false`

`harvester.date.granulatiry=yyyy-MM-dd`

`harvester.from.date=1000-01-01`

`harvester.to.date=9999-12-30`

`harvester.threads=8`

`log.file.path=/path/to/logs/`

Depending on the operating system of your machine open cmd (for Windows) a bash command program(for linux),change to directory where HarvesterStandalone.jar is located and enter the following:

> java -jar HarvesterStandalone.jar input_url local_output_folder metadata_schema set_name

When the HarvesterStandalone completes its run in the local_output_folder given in previous step you can find the harvested metadata.

## Log file structure

date repo_name repo_ip schema ALL NEW|UPDATED|DELETED metadata_identifier