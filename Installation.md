# Installation

Cette page décrit comment installer l'application Ades sur votre propre serveur.

Il s'agit d'une application PHP qui doit communiquer avec une base de données MySQL.  
L'application PHP doit être servie par un serveur Apache.  
En théorie ce n'est pas obligé de faire tourner ça sur un serveur Apache mais en pratique, c'est le plus simple.

Le plus simple, c'est aussi de tout servir via des container Docker.

- [Image docker](#image-docker)
- [Dépendances](#dépendances)
- [Installation manuelle](#installation-manuelle)

## Image docker

L'application est packagée dans une image docker:  
https://hub.docker.com/repository/docker/tuantu/ades

Cette image contient:
- un serveur Apache configuré pour servir l'application
- les librairies PHP et MySQL nécessaires à l'application

En principe, il suffit donc de lancer cette image et de s'y connecter dans son browser.  
L'application va alors lancer l'assistant d'installation qui va demander à l'utilisateur les paramètres de connexion à la db.  

L'application a besoin de stocker quelques éléments de configuration et de données sur le disque, dans le répertoire `/ades/local` à l'intérieur du container.  
Il faut donc monter un volume persistant sur ce chemain pour que les données ne soient pas perdues au prochain redémarrage du container.

Un configuration typique du container est donc décrite par le fichier `docker-compose` suivant:
```yaml
version: "3"
services:
  ades:
    image: tuantu/ades
    ports: ["80:80"]
    volumes:
      - ades_local:/ades/local
volumes:
  ades_local:
```

Pour plus d'informations sur la construction de cette image, veuillez-vous référer au code source, dans le répertoire: [`docker/dist`](../blob/master/docker/dist).

## Dépendances

Cette application nécessite un serveur MySQL 5.5 (en tout cas, il a été confirmé qu'elle fonctionne avec une MySQL 5.5 et qu'avec une MariaDB 10.5 elle ne fonctionne pas).  

De plus elle nécessite de tourner sous PHP 5.6: elle n'a pas été testée avec des versions plus récentes.  
Par contre, il est confirmé qu'elle fonctionne également avec PHP 5.4.

Il est assez aisé d'installer un serveur MySQL 5.5 en utilisant les images Docker officielles: https://hub.docker.com/_/mysql

Typiquement, la configuration sera:
```yaml
version: "3"
services:
  db:
    image: mysql:5.5
    environment:
      - MYSQL_ROOT_PASSWORD=password
    volumes:
      - mysql_data:/var/lib/mysql
volumes:
  mysql_data:
```

## Installation manuelle

Il est fortement recommendé d'utiliser l'image Docker mais si vous voulez vraiment héberger vous-même l'application dans un serveur Apache, vous pourrez trouver quelques indications dans le fichier [Install.fr.md](../blob/master/INSTALL.fr.md).

Ceci dit, il est aussi possible de répliquer la configuration du serveur inclus dans l'image en inspectant les fichier de build de l'image.  
Pour plus de détails, veuillez-vous référer au répertoire [`docker/dist`](../blob/master/docker/dist).

