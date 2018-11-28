To separately install Docker, use following command:

`bash -c "$(wget https://raw.githubusercontent.com/unixslayer/toolbox/master/tools/docker.sh -O -)"`

Docker will be installed both with docker-compose and docker-machine.

Current user will also be added to `docker` group to avoid using sudo everytime docker service is called. Adding user to group requires relogin.

Read more about Docker in its [official docs](https://docs.docker.com/).
