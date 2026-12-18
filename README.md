# La boîte à excuses du dev

TP3 Automatisation — BUT INFO 3. Suivez l'énoncé du TP.

> **À compléter par l'équipe** (voir l'énoncé du TP).

## Équipe

| SCHOU Lilian | Propriétaire |
| PLANCHER Mattéo | Pas propriétaire|

## Production

URL : postgresql://excuses:excuses@localhost:5432/excuses

## Lancer le projet en local

podman machine init
Looking up Podman Machine image at quay.io/podman/machine-os:6.2 to create VM
Getting image source signatures
Copying blob 3f8558bc4830 done |
Copying config 44136fa355 done |
Writing manifest to image destination
3f8558bc483023f0644154752a31aa7db6bcd9f31e27e8302ceb7cf4f3ff2a81
Extracting compressed file: podman-machine-default-arm64.raw: done  
Machine init complete
To start your machine run:

    podman machine start

lschou@MacBook-de-Lilian Automatisation % podman machine start
Starting machine "podman-machine-default"

This machine is currently configured in rootless mode. If your containers
require root permissions (e.g. ports < 1024), or if you run into compatibility
issues with non-podman clients, you can switch using the following command:

    podman machine set --rootful

API forwarding listening on: /var/run/docker.sock
Docker API clients default to this address. You do not need to set DOCKER_HOST.

Machine "podman-machine-default" started successfully
lschou@MacBook-de-Lilian Automatisation % podman volume create excuses-data

excuses-data
lschou@MacBook-de-Lilian Automatisation % podman run -d \
 --name excuses-db \
 -e POSTGRES_USER=excuses \
 -e POSTGRES_PASSWORD=excuses \
 -e POSTGRES_DB=excuses \
 -v excuses-data:/var/lib/postgresql/data \
 -p 5432:5432 \
 docker.io/library/postgres:16
Trying to pull docker.io/library/postgres:16...
Getting image source signatures
Copying blob sha256:a98f17e849344a698136ac81f228534b4fd3df23fa8f722421ad4b8d255e4ba3
Copying blob sha256:d0e67d55c4294c43c1397da73679c0606df11fac8addb46a556329bda85c6fdd
Copying blob sha256:e06a4473860e64b6823f5289952723d2895544b2b2b9eb89918758aee645fd4d
Copying blob sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6
Copying blob sha256:a5785e3c199a59ef1f8cb30f4ec3040fe22ad5011ed98657552b4d7afe3f93fa
Copying blob sha256:b77008caa3a327bad68c650754c5fc478d081997d28665f65267602ef381f547
Copying blob sha256:b85da675f6c12d56c225564c4a30331cf6eb9c832a032c5ee1f02da64df19cfb
Copying blob sha256:74359c2d0fa55722f652f8e50bea95a680392ea903e4a47b5a899e96252b1930
Copying blob sha256:d22bd7114d7ebe0605300421551060d47cf442f7730b568cfbf573ac750f4901
Copying blob sha256:b8476a5c109058bb9c8250330800e0d83ae8bf4c29624fbf8cd4699ff33bae7f
Copying blob sha256:b445cdf19b17d300c3181a49179953434f48e17114796d1fe0d15eb1fd91ef42
Copying blob sha256:4d6f004a3e5c84ae8a00d6c281b8f11dce4368b731d225638c8bad140ba347d5
Copying blob sha256:c1667359b3efa4824ae8d476bfea31250ea5fe49fc8c07a9cc9bd2d50d7c2c21
Copying config sha256:6387a9669d163a3bf848923cabb14b1a0639c30fc3727beebd9f05bf06537716
Writing manifest to image destination
2d0c17cf14d417df6fd937e4484ebed2cacaeaf2776e172079672a3eadb16197
lschou@MacBook-de-Lilian Automatisation % podman ps
podman logs excuses-db
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES
2d0c17cf14d4 docker.io/library/postgres:16 postgres 25 seconds ago Up 25 seconds 0.0.0.0:5432->5432/tcp excuses-db
The files belonging to this database system will be owned by user "postgres".
This user must also own the server process.

The database cluster will be initialized with locale "en_US.utf8".
The default database encoding has accordingly been set to "UTF8".
The default text search configuration will be set to "english".

Data page checksums are disabled.

fixing permissions on existing directory /var/lib/postgresql/data ... ok
creating subdirectories ... ok
selecting dynamic shared memory implementation ... posix
selecting default max_connections ... 100
selecting default shared_buffers ... 128MB
selecting default time zone ... Etc/UTC
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
syncing data to disk ... ok

Success. You can now start the database server using:

    pg_ctl -D /var/lib/postgresql/data -l logfile start

initdb: warning: enabling "trust" authentication for local connections
initdb: hint: You can change this by editing pg_hba.conf or using the option -A, or --auth-local and --auth-host, the next time you run initdb.
waiting for server to start....2026-12-18 14:20:05.710 UTC [44] LOG: starting PostgreSQL 16.16 (Debian 16.16-1.pgdg13+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit
2026-12-18 14:20:05.710 UTC [44] LOG: listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
2026-12-18 14:20:05.712 UTC [47] LOG: database system was shut down at 2026-12-18 14:20:05 UTC
2026-12-18 14:20:05.713 UTC [44] LOG: database system is ready to accept connections
done
server started
CREATE DATABASE

/usr/local/bin/docker-entrypoint.sh: ignoring /docker-entrypoint-initdb.d/\*

waiting for server to shut down....2026-12-18 14:20:05.858 UTC [44] LOG: received fast shutdown request
2026-12-18 14:20:05.860 UTC [44] LOG: aborting any active transactions
2026-12-18 14:20:05.860 UTC [44] LOG: background worker "logical replication launcher" (PID 50) exited with exit code 1
2026-12-18 14:20:05.860 UTC [45] LOG: shutting down
2026-12-18 14:20:05.860 UTC [45] LOG: checkpoint starting: shutdown immediate
2026-12-18 14:20:05.891 UTC [45] LOG: checkpoint complete: wrote 935 buffers (5.7%); 0 WAL file(s) added, 0 removed, 0 recycled; write=0.011 s, sync=0.019 s, total=0.032 s; sync files=301, longest=0.005 s, average=0.001 s; distance=4346 kB, estimate=4346 kB; lsn=0/1942FF0, redo lsn=0/1942FF0
2026-12-18 14:20:05.894 UTC [44] LOG: database system is shut down
done
server stopped

PostgreSQL init process complete; ready for start up.

2026-12-18 14:20:05.972 UTC [1] LOG: starting PostgreSQL 16.16 (Debian 16.16-1.pgdg13+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit
2026-12-18 14:20:05.972 UTC [1] LOG: listening on IPv4 address "0.0.0.0", port 5432
2026-12-18 14:20:05.972 UTC [1] LOG: listening on IPv6 address "::", port 5432
2026-12-18 14:20:05.973 UTC [1] LOG: listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
2026-12-18 14:20:05.974 UTC [60] LOG: database system was shut down at 2026-12-18 14:20:05 UTC
2026-12-18 14:20:05.976 UTC [1] LOG: database system is ready to accept connections
lschou@MacBook-de-Lilian Automatisation % podman exec -i excuses-db psql -U excuses -d excuses < db/schema.sql
podman exec -i excuses-db psql -U excuses -d excuses < db/seed.sql
zsh: no such file or directory: db/schema.sql
zsh: no such file or directory: db/seed.sql
lschou@MacBook-de-Lilian Automatisation % ls
boite-a-excuse-du-dev
lschou@MacBook-de-Lilian Automatisation % cd boite-a-excuse-du-dev
lschou@MacBook-de-Lilian boite-a-excuse-du-dev % podman exec -i excuses-db psql -U excuses -d excuses < db/schema.sql

CREATE TABLE
lschou@MacBook-de-Lilian boite-a-excuse-du-dev % podman exec -i excuses-db psql -U excuses -d excuses < db/seed.sql

INSERT 0 8
lschou@MacBook-de-Lilian boite-a-excuse-du-dev % podman exec -i excuses-db psql -U excuses -d excuses -c "SELECT id, categorie, votes, texte FROM excuse;"

id | categorie | votes | texte  
----+-----------+-------+-------------------------------------------------------------
1 | PROD | 12 | Ça marchait sur ma machine.
2 | PROD | 9 | C'est un problème de cache, videz-le et réessayez.
3 | TESTS | 7 | Le test est instable, il passe une fois sur deux.
4 | GIT | 15 | J'ai fait un git push --force sans le faire exprès.
5 | GIT | 3 | Il y avait un conflit de merge invisible dans le lockfile.
6 | REUNION | 5 | Je n'avais pas reçu l'invitation à la réunion.
7 | CLIENT | 9 | Le client a changé le besoin hier soir, après la livraison.
8 | MATERIEL | 0 | Mon ordinateur a redémarré tout seul pour une mise à jour.
(8 rows)

lschou@MacBook-de-Lilian boite-a-excuse-du-dev % podman rm -f excuses-db
excuses-db
lschou@MacBook-de-Lilian boite-a-excuse-du-dev % podman rm -f excuses-db
lschou@MacBook-de-Lilian boite-a-excuse-du-dev % podman volume create excuses-data

Error: volume with name excuses-data already exists: volume already exists
lschou@MacBook-de-Lilian boite-a-excuse-du-dev % podman run -d \  
 --name excuses-db \  
 -e POSTGRES_USER=excuses \
 -e POSTGRES_PASSWORD=excuses \
 -e POSTGRES_DB=excuses \
 -v excuses-data:/var/lib/postgresql/data \
 -p 5432:5432 \
 docker.io/library/postgres:16
a806aa299d325265c85b641c94067bdcace64dfdbab72ecbd14fc4e48fa93997

## Tests à la main

Pour chaque fonctionnalité : « conforme » ou « écart constaté » (décrivez l'écart).

| Fonctionnalité             | Local    | Production |
| -------------------------- | -------- | ---------- |
| F1 — Lister les excuses    | conforme |            |
| F2 — Ajouter une excuse    | conforme |            |
| F3 — Voter                 | conforme |            |
| F5 — Dégainer une excuse   | conforme |            |
| F6 — Filtrer par catégorie | conforme |            |
| F7 — Point de santé        | conforme |            |

## Réponses aux questions de la partie 1

1. Oui, les excuses sont toujours là, car nous avons créé un volume pour notre base de données et ce volume ne disparaît pas lors de la suppresion du conteneur.

2. Ce fichier se trouve dans le .gitignore, ce qui permet de ne pas suivre les fichiers se trouvant dans celui-ci (et donc de ne pas les commiter et de les protèger). Le fichier commité à la place est .env.example, il sert de modèle pour permettre aux autres développeurs de déployer l'application de leur côté en connaissant et en modifiant les différentes variables d'environnement requises.

## Capture : fusion bloquée par la CI

[Lien pull request](https://github.com/vector6376/boite-a-excuse-du-dev/pull/5)
