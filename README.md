# Dimension gluante

Une patate chaude délirante pour 1 à 4 joueurs : attrape la bestiole, fais le geste demandé, lance-la dans un portail avant que ça explose, puis nettoie ton écran.

- **Seul** contre 3 robots
- **À 2** sur un seul téléphone posé à plat
- **2 à 4 téléphones** sur une table, reliés par QR code ou code de 4 lettres

Sans compte et sans installation : c'est une page web (`index.html`), à servir telle quelle.

Chaque téléphone a besoin d'une connexion à Internet (wifi ou carte SIM), pas forcément la même. La mise en relation passe par le serveur public de PeerJS, puis les téléphones communiquent directement. Si le réseau l'empêche, les messages passent, chiffrés, par des serveurs MQTT publics de test (EMQX, HiveMQ) : suffisant pour essayer, à remplacer par un serveur dédié pour un vrai lancement.

Bibliothèques : PeerJS (MIT), MQTT.js (MIT), qrcode-generator (MIT, licence dans le fichier), police Chewy (Apache 2.0). Voir `licences/`.
