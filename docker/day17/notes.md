docker --version
docker info
docker run --rm hello-world
docker run -d \
  --name geo-web \
  -p 8080:80 \
  nginx:stable

docker ps
docker stop geo-web
docker ps -a
docker start geo-web
docker logs geo-web
docker volume create geo-pgdata

docker exec -it geo-postgres \
  psql -U postgres -d geodb_docker
