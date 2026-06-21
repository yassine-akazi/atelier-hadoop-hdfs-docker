# Atelier Hadoop HDFS avec Docker

## Description
Ce dépôt contient la réalisation complète du TP **Maîtriser Hadoop HDFS avec Docker**. L’objectif est de lancer un cluster Hadoop HDFS avec Docker Compose, manipuler des fichiers dans HDFS et comprendre les notions de NameNode, DataNodes, blocs, réplication et tolérance aux pannes.

## Architecture du projet
```text
atelier-hadoop-hdfs-docker/
├── README.md
├── docker-compose.yml
├── config
├── datasets/
│   ├── ventes_janvier.csv
│   ├── ventes_fevrier.csv
│   ├── ventes_mars.csv
│   └── clients.csv
├── scripts/
│   └── commandes-hdfs.sh
├── results/
│   ├── dfsadmin-report.txt
│   ├── fsck-raw.txt
│   └── exercice-results.txt
└── rapport/
    └── rapport-hadoop-hdfs.md
```

## Prérequis
```bash
docker --version
docker compose version
```

## Lancement du cluster
```bash
docker compose up -d
docker compose ps
```
Interface web du NameNode : `http://localhost:9870`

## Connexion au conteneur NameNode
```bash
docker compose exec namenode bash
hadoop version
hdfs dfs -ls /
```

## Commandes principales du TP
```bash
hdfs dfsadmin -report
hdfs dfs -mkdir -p /atelier/input /atelier/output /atelier/archive /atelier/logs
hdfs dfs -mkdir -p /datalake/ventes/raw /datalake/ventes/processed /datalake/ventes/archive
hdfs dfs -put -f /tmp/datasets/*.csv /datalake/ventes/raw/
hdfs dfs -cat /datalake/ventes/raw/ventes_janvier.csv
hdfs dfs -cp /datalake/ventes/raw/*.csv /datalake/ventes/archive/
hdfs dfs -get -f /datalake/ventes/raw/ventes_janvier.csv /tmp/export/
hdfs dfs -du -h /datalake/ventes/raw
hdfs dfs -count /datalake/ventes/raw
hdfs fsck /datalake/ventes/raw -files -blocks -locations
hdfs dfs -setrep -w 3 /datalake/ventes/raw/*.csv
```

## Exercice de synthèse
```bash
hdfs dfs -mkdir -p /exercice/raw /exercice/archive /exercice/export
cat > /tmp/clients.csv <<'EOF'
id_client,nom,ville,pays
1,Ahmed,Casablanca,Maroc
2,Fatima,Rabat,Maroc
3,Youssef,Fes,Maroc
4,Sara,Marrakech,Maroc
EOF
hdfs dfs -put -f /tmp/clients.csv /exercice/raw/
hdfs dfs -cat /exercice/raw/clients.csv
hdfs dfs -cp -f /exercice/raw/clients.csv /exercice/archive/
hdfs dfs -get -f /exercice/raw/clients.csv /tmp/export/
hdfs dfs -du -h /exercice/raw/clients.csv
hdfs fsck /exercice/raw/clients.csv -files -blocks -locations
hdfs dfs -setrep -w 3 /exercice/raw/clients.csv
hdfs dfs -ls -R /exercice
```

## Réponse de synthèse
HDFS est un système de fichiers distribué conçu pour stocker de grands volumes de données. Le NameNode joue le rôle de gestionnaire central des métadonnées : il connaît les fichiers, leurs blocs et les DataNodes qui contiennent ces blocs. Les DataNodes stockent réellement les données sous forme de blocs.

La réplication est essentielle dans HDFS. Avec un facteur de réplication égal à 3, chaque bloc est copié sur trois DataNodes différents. Si un DataNode tombe en panne, HDFS peut encore lire les données à partir des autres copies. Cela garantit la disponibilité et améliore la tolérance aux pannes.

Dans ce TP, les fichiers CSV sont petits, donc chaque fichier est stocké dans un seul bloc. La commande `fsck` montre l’emplacement des blocs et confirme que les fichiers sont sains. L’arrêt d’un DataNode ne provoque pas de perte immédiate, car les autres DataNodes conservent des copies des blocs.

## Conclusion
Ce TP m’a permis de comprendre le fonctionnement pratique de Hadoop HDFS avec Docker. J’ai appris à lancer un cluster, créer une arborescence, envoyer et lire des fichiers, analyser les blocs, modifier la réplication et simuler une panne. HDFS est donc une solution adaptée au stockage distribué dans les architectures Big Data, surtout lorsque la tolérance aux pannes et la disponibilité des données sont importantes.
