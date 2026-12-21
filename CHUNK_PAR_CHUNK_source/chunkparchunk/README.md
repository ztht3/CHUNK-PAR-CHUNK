# CHUNK PAR CHUNK — Fabric 1.21.11

Projet source du mod Minecraft Java **CHUNK PAR CHUNK**, mod Fabric solo.

## Environnement

- Minecraft Java : 1.21.11
- Java : JDK 21
- Fabric Loader : 0.18.1
- Fabric API : 0.141.7+1.21.11
- Fabric Loom : 1.14 (branche snapshot)
- Mappings : Mojang officiels via Loom

Références de compatibilité :
- https://www.fabricmc.net/2025/12/05/12111.html
- https://github.com/FabricMC/fabric-docs/blob/main/reference/1.21.11/build.gradle
- https://modrinth.com/mod/fabric-api/version/0.141.7%2B1.21.11

## Compiler

1. Installer un JDK 21.
2. Installer Gradle 8.14 ou une version compatible avec Fabric Loom 1.14.
3. Ouvrir un terminal dans le dossier du projet.
4. Lancer `gradle build`.
5. Le JAR remappé sera produit dans `build/libs/` (prendre le fichier sans `-sources`).
6. Copier ce JAR dans `.minecraft/mods/` avec Fabric API 0.141.7+1.21.11.

Le premier build télécharge Minecraft, Loom, Fabric Loader et Fabric API. Une connexion internet est nécessaire.

## Commandes

- `/chunk info` : affiche le chunk actuel, la progression, l'âge, le prix suivant et les morts.
- `/chunk buy` : achète le premier chunk verrouillé adjacent au chunk où se trouve le joueur.
- `/chunk shop` : affiche l'échange disponible.
- `/chunk trade coal` : échange 16 charbons contre 1 lingot de fer.
- `/chunk unlock <x> <z>` : déblocage administratif (permission 2).
- `/chunk reset` : réinitialisation administrative (permission 2).
- `/chunk reload` : recharge la configuration (permission 2).

## Sauvegarde et configuration

- Configuration : `config/chunkparchunk.json`.
- Progression : `saves/<nom_du_monde>/data/chunkparchunk-progress.json`.
- La progression est sauvegardée périodiquement et à l'arrêt du serveur intégré.
- Les chunks débloqués ne sont pas supprimés à la mort.

## État honnête de cette première version (0.1.0)

Cette livraison est une **base jouable de développement**, pas encore la version finale correspondant à toutes les sections du cahier des charges.

Déjà codé dans cette base :
- sauvegarde par monde ;
- déblocage individuel de chunks voisins et vérification côté serveur ;
- retour à la dernière position sûre lorsqu'on entre dans un chunk verrouillé ;
- achats avec retrait automatique des objets ;
- prix progressifs configurés dans le JSON ;
- 5 âges déterminés par seuils configurables ;
- particules de bordure ;
- HUD en barre d'action ;
- compteur de morts ;
- événements simples (vague de zombies, ravitaillement, pluie de ressources) ;
- récompense de chunk mystère ;
- boutique avec un échange ;
- notifications et jalons de 1, 10 et 50 chunks ;
- commandes info, buy, unlock, reset, reload et shop.

À développer dans les étapes suivantes avant de parler de version complète :
- écran d'achat interactif et HUD graphique ;
- vraie génération de coffres/structures/météorites pour les chunks mystères ;
- recettes d'échange supplémentaires et équilibrage ;
- succès Minecraft enregistrés comme advancements, avec suivi du Nether et de l'Ender Dragon ;
- boss optionnels avec arènes et récompenses ;
- objectifs détaillés par âge et suivi de progression vers le dragon ;
- tests automatisés et vérification en jeu sur une installation 1.21.11 réelle.

Aucun JAR compilé n'est inclus dans cette livraison : l'environnement de cette session ne possède pas Gradle installé et le build ne peut donc pas être certifié ici. Ne considère pas ce projet comme testé en jeu tant qu'il n'a pas été compilé et lancé dans Minecraft.
