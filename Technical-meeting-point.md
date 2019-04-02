# Tuesday April, 2nd 2019
### Issues :
https://github.com/ifb-git/ProteoRE/issues/214
- Feature non attrapé dans les jsons
- Modèle de données modifié cette année
- Changer la source et prendre le XML pour avoir un fichier à downloader et être moins dépendant de la stabilité de l’API
=> En l’état actuel des choses seul la version 2018 est complète
-> VL envoie le script de test à Flo
-> A désinstaller dans le XML


https://github.com/ifb-git/ProteoRE/issues/215
-> Pour tous les outils en mode copy-paste, pas + de 5000 arguments
-> A faire lors de la mise à jour des différentes outils

https://github.com/ifb-git/ProteoRE/issues/207
En attente du redémarrage

### Com : 3 abstracts
- Abstract Jobim : VL y va
- Abstract GCC : YV et FC y vont
- Abstract HPP : talk invité de YV


# Tuesday March 26th 2019
### Points administration :
- **Admin Proteore.org** :
	- besoin accès ssh
	- envoi des credentials à Flo
	- + procédure redémarrage

- **Admin migale-proteore**
	- envoi credentials + procédure

- Ajouter Flo dans contact@proteore.org

Ouverture Issue Github journal admin migale-proteore + proteore.org


- **Flo est équipée d’un erreur Galaxy + Centos7 **
- A installé Centos 7 + Galaxy
- Sera opérationnelle pour Roscoff 


- **Tests :**
- Yves produit deux workflows qui font tourner l’ensemble des outils

- **DataManager :**
- Banques désynchronisées
	- Deux releases : 2018, 2019
	- David a repris pour 2019 avec DataManager. Qqch a merdé pour 2019 sur le nombre de segments TM.

- Problème des TM à 0 dans NextProt
	- Val & Flo investiguent

- Ressource 2018 pas réferencée sur proteore.org et  migale-proteore
	-> pas normal

- **Communication :**
	- Remercier Dave Clements pour l’inscription
	- VL s’inscrit à ML dans instances publiques
	- Yves met à jour la page statique sur GitHb pour mentionner la  dernière publi. Flo la met à jour sur Proteore.org
	
	- Papier à soumettre dans Proteomics. Recherche biomarqueurs. Fin avril.  Mentionner DataManager dans le Mat&Met. Deadline pour le 20 avril.
	- Yves Keynote speaker invité dans un workshop invité à St Malo ( C-HPP) 13 mai. « Exploring the dark side of the human Proteome using the Proteore platform »
	
	- Yves soumet un abstract à Jobim (Valentin y sera)
	- Yves et Flo iront sans doute à la GCC à Fribourg

- **NNCR :** 
	- Planning?
	- proteore.org



# Monday January 28th 2019
- **peptide atlas ressource** : mettre à jour le data manager avec la nouvelle API de peptide atlas, mettre a jour les fichiers ressources de "Get MS/MS observations in tissue/fluid" [#186](https://github.com/ifb-git/ProteoRE/issues/186)
- **interactome** : modif interface et fichiers outputs, voir bug souris: [#180](https://github.com/ifb-git/ProteoRE/issues/180)
- **protein feature souris** : faire l'outil [#185](https://github.com/ifb-git/ProteoRE/issues/185)
- **id converter** : voir pour ne garder que les uniprot "reviewed" dans les fichiers refs, à partir du fichier ".dat", -> simplification du fichier sortie pour l'utilisateur.
- ajouter de l'espace à la VM proteore.org 
- relecture du hands_on 2 (biomarkers selection)

# Tuesday January 22th 2019
- voir le problème des fichiers json avec planemo (questionner la communauté)
- id converter (dernière version sur dev-migale) à tester (Yves et Florence)
- régler le problème du data manager (fichier loc non mis à jour)
- voir le problème de création d'environnement conda sur dev-migale (le numéro de version de package à installer n'est pas récupéré via le toolshed)
- finir les hands on
- créer l'outil d'annotation pour la souris #185

# Monday January 14th 2019
- supports pédagogique (hands on) pour les deux use case
- mise à jour peptide atlas (Yves)
- mise à jour du data manager
- voir avec Céline Fleury pour l'ordre de mission sur Grenoble en février (7-8)
- **VM proteore**: augmenter les ressources de la VM
- **id_converter**: tester les performances d'id_converter.py
- Fixer une date pour la venue de Florence à Jouy (28 février/ 1er Mars ?)


# Monday January 7th 2019

* formation proteore : 
    - faire le support pédagogique (hands on) à partir du tuto use case 1 de proteore.org
    - (Un potentiel use case "selection de biomarqueur)
    - présentation et prise en main de galaxy d'approximativement 1H30
    - faire des slides sur google drive pour la présentation de galaxy (Yves doit créer un dossier partagé)
    - finir la trame des documents pour lundi
* Commencer à faire l'outil interactome (from scratch)
    - voir issue [#180](https://github.com/ifb-git/ProteoRE/issues/180) 
* **add_expression_data (mouse)** :  voir l'API pour les protéines de souris
* voir avec Céline Fleury pour l'ordre de mission sur Grenoble en février (7-8)
* **VM proteore**: augmenter les ressources de la VM
* **id_converter**: tester les performances d'id_converter.py (et du data manager)

# Monday november 26th 2018

- maj proteore.org -> 18.09
- **add human expression data**, **add human protein features** : régler le problème de doublons
- **id converter** : voir le problème d'inconsistance de conversion
- mettre tous les outils dans beta tools
- **outils kegg** définir les nouveaux noms (Yves et Florence)
- **data manager** : faire la doc

# Monday november 12th 2018

- mettre toutes les cellules vides des tsv output en "NA" pour tous les outils
- voir pour corriger le problème "PYTHONPATH"/python-future -> source conda
- voir pour le problème de kegg visualization lié aux ressources (pb avec plus de 10 pathways).
- **kegg pathway identification** : ajouter geneID en input
- **kegg pathway visualization** : ajouter kegg ID en input
- basculer les outils de dev-migale dans beta tools sur proteore.org
- déposer la dernière version de goprofiles (1.44.0) sur bioconda (pull request)

Dans un second temps : 
- **heatmap** : tester et faire la doc
- **interactome visual tool** : reprendre l'outil de visualisation développé par Lisa
- **String visualization tool** : à prévoir

Formation : 
- **Grenoble** : 6-8 février 2019
- **Paris** : 12-15 mars 2019


# Tuesday november 6th 2018

- ajout de 2 beta testeurs pour les tests
- **goprofiles** : mettre les details de l'erreur avec le package org.Rn.eg.db (3.5.0), voir pour mettre à jour Goprofiles sur anaconda cloud
- replace each missing data by a "NA" for each tool.
- harmonisation et vérification des outils (copy/paste, NA output, warnings, doc, tests, etc)
- **formation**: semaine 11 à confirmer

# Monday october 29th 2018

* copier test dataset (données partagées sur proteore) sur dev-migale
* **kegg visualization** : refaire la doc et l'IHM, vérifier que l'outil accepte les décimales séparées par des "," ou des "."
* mettre à jour le milestones pour la release 1.2
* harmoniser la sélection d'espèce entre les outils et limiter à Human, mouse et rat.
* mettre à jour les dépendances org.db (org.hs.eg.db etc) 3.5.0 -> 3.6.0
* revoir la méthode de génération du fichier nextprot_result.txt, voir pour l'integrer au data manager.
* Voir pour utiliser un outils heatmap ou améliorer l'outil existant.
* Tester les outils avec le jeu de données "rat"

# Monday, october 22th 2018

* **data manager** : création des fichiers refs pour id_converter fonctionnel, **id converter** doit être modifier pour intégrer ces fichiers : un menu déroulant pour choisir l'espèce et un autre pour choisir la version du fichier ref.
* **protein features** : régler le problème de fichier output avec plus de lignes, très certainement dû au "merge" des data.frame dans l'outil. 
* **kegg_pathway_identification** : on reste avec les KEGG ID pour l'instant, améliorer la documentation, voir pour faire un lien vers **id converter**
* **kegg pathway visualization**  : régler le bug rencontré par Yves, problème avec les IDs en input

# Monday, october 15th 2018

* mettre topGO et cluster profiler sur proteore (beta tools)
* **harmonisation** : accepter les copier/coller à partir d'output d'outils web ou de feuille excel dans les input (expace, tab, \n separated), mettre tous les fichiers textes output en .tsv
* **TopGO** : ajouter l'option jeu de données background
* source de l'outils NG-CHM heatmap
* **data manager** : ajouter la création des fichiers refs pour id_converter.
* **kegg tools** : tester les outils keggs avant la release
* renommer les outils


# Tuesday, october 02th 2018

* **kegg tools** : finaliser les deux outils kegg pour la release
    * kegg pathway identification and coverage : KEGG gene ID seulement en input, faire la doc en conséquence
    * kegg pathway mapping : changer le nom pour kegg pathway visualization, mettre les graphs  output dans un dataset collection, finaliser l'interface et la doc, dans l'ideal ajouter les KEGG ID en input.
* **harmoniser les fichiers output** : mettre tous les fichiers txt, tab et csv en tsv. Ne pas ajouter l'extension du fichier (.tsv) dans le nom des dataset car galaxy l'ajoute automatiquement lors du téléchargement.
* **TopGo** : Permettre à l'utilisateur de renseigner son propre jeux de gènes background pour l'enrichissement de termes GO.
* reserver une salle pour la training session

# Monday, september 24th 2018
* **beta tools** : supprimer de proteore, revenir à l'ancien fonctionnement en testant les outils sur dev-Migale
* **id_converter** : lister les formats d'id disponibles pour l'homme et la souris, retirer OMIM de la souris
* **ID KEGG** : ajouter comme format d'input ID-KEGG dans les deux outils kegg (mapping et identification)
* **kegg pathway identification and coverage** : régler le problème de coverage (item 55 historique partagé par Yves), changement de nom pour "kegg pathway identification and coverage"
* **harmoniser les fichiers output** : mettre tous les fichiers txt, tab et csv en tsv. Ne pas ajouter l'extension du fichier (.tsv) dans le nom des dataset car galaxy l'ajoute automatiquement lors du téléchargement.
* **TopGo** : Permettre à l'utilisateur de renseigner son propre jeux de gènes background pour l'enrichissement de termes GO.
* **KEGG pathway mapping** : mieux définir les inputs (fold change), utiliser un seul champ pour le renseignement des colonnes avec des données fold change d'expressions (ex : "c2,c5,c6")
* **Librairie proteore** : créer une librairie (user proteore) pour mettre en commun les datasets nécessaires pour tester les outils.
* **tuto workflow** : mettre à jour le tuto use case 1 et ajouter le tuto d'Yves.

# Monday, september 17th 2018

* **Mise à jour officielle d'outils** : 
  * id_converter
  * filter_by_keywords or numerical value
  * number of MS/MS observations in a tissue (from Peptide Atlas)
  * kegg pathway coverage
  * go profile
* **Changement nom d'outils**:
  * Compute KEGG pathways coverage using KEGG REST api -> KEGG pathways coverage
  * Retrieve tissue-specific expression data - from HPA (Human Protein Atlas) - no input required -> Retrieve tissue-specific expression data
* **TopGo** : test package org.at.tair.db at et ajout nom d'espèce dnas le menu déroulant
* **cluster profiler** : voir les problèmes de fichiers output (graph), mettre en option le barplot, dotplot par défaut
* **KEGG pathway mapping** : 
  * ajouter le "rat" dans les espèces disponibles
  * partager historique pour les données d'expressions
  * gérer les nombres décimaux avec "." ou "," -> output en conséquence
  * gérer les "", "NA" et 0 pour les données d'expressions
* **Heatmap from uto table** : faire la doc, partager historique, harmoniser input
* **Heatmap w4m** : partager historiques avec les 3 inputs nécessaires
* **Harmonisation** : 
  * ne pas afficher les warnings 
  * mettre les mêmes input partout pour les colonnes ("c")
  * mettre le séparateur "," partout pour les copier/coller de numéro d'accesion etc


# Monday, september 03th 2018

* **problèmes de dépendances de topgo et goprofile** : Problème lié à planemo, essayer de voir si une mise à jour de planemo corrige le problème.
* **id converter** : species Human et Mus musculus deja présente
* **outils go** : ajouter l'option mus musculus et corriger les problèmes de graphiques vierges, probablement dû à des problèmes de dépendances.
* **Workflow proteore** : mettre à jour le workflow proteore
* **Documentation et interface** : Yves et Florence doivent voir avec David pour finaliser l'interface des outils en beta test ainsi que faire les documentations.
* **heatmap tool** : voir les outils et visualizations existants sur galaxy, voir si une modification de l'outils de base est faisable et utile (pull request). Tests possible sur use.galaxy.eu
* **cystoscape** : Tester la rapidité de cytoscape et visual interactome avec différents jeux de données (voir le nombre de noeuds gérés etc)
* **Deadline release 1.2** : Prévoir la release 1.2 de proteore.org pour début octobre, faire un milestone sur github (modifier celui existant proteore 2.0)
* **Data table path** : faire en sorte qu'il n'y ai pas besoin de modifier le chemin des data tables manuellement pour les outils installés à partir du toolshed. Le but étant d'intaller un outil en un clique et qu'il soit fonctionnel directement. (à l'exeption des outils utilisant un data manager) 
* **RDV ProteomX** : le 27/09/18 sur Paris, potentiellement à Pasteur (7 personnes)


# Monday, august 27th 2018

* **page d'accueil proteore** : lien vers la page data sources, lien vers la page de l'actu proteore (salon, posters, etc) à mettre en ligne lots de la nouvelle release
* **tests des visualisations** : jeux de données pour tester plus en profondeur les outils de base pour créer des histogrammes. Tester la visualisation de cytoscape et définir l'orientation de la visualisation développée par Lisa.
* **release proteore** : attente des retours sur les outils à tester, mettre à jour "Filter by keywords or numerical value", "id_converter","top go", "go profiles", "cluster profiles", ajouter "number of MS/MS observations in a tissue","find pathways (keggrest)" et "pathway mapping (pathview)"
* **proteore beta tools** : ajouter heatmap lorsque la version beta est finie
* **outils à tester** : 
  - find pathways : script fait à partir de celui de Florence (keggrest)
* **problèmes de dépendances de topgo et goprofile** : voir quel est exactement le problème (version R 3.4.1) et si changer le format des images (png) peut résoudre le problème (David et Florence).
* **visualize interactome** : créer une issue, fonctionne uniquement en local
* **communication** : prendre contact avec David Clements
* **formation** : définir le contenu de la formation (prise en main de Galaxy, utilisation proteore), le publique visé, les lieux de la formation et la date.
* **ProteomX** : définir une date de rencontre, 27/09/18 ou 02/10/18 ? 
* **mettre à jour proteore.org** : passer en version 18.05 (17.09 actuellement)
* **outils mis à jour sur proteore.org** : faire la doc et améliorer l'interface.

# Wednesday, august 22th 2018

* **page d'accueil proteore** : lien vers la page data sources, lien vers la page de l'actu proteore (salon, posters, etc)
* **proteore beta** : mettre les outils de la future release dans une section beta de proteore
* **tests des visualisations** : jeux de données pour tester plus en profondeur les outils de base pour créer des histogrammes. Tester la visualisation de cytoscape et définir l'orientation de la visualisation développée par Lisa.
* **release proteore** : attente des retours sur les outils à tester, mettre à jour "Filter by keywords or numerical value", "id_converter","top go", "go profiles", "cluster profiles", ajouter "number of MS/MS observations in a tissue","find pathways (keggrest)" et "pathway mapping (pathview)"
* **outils à tester** : 
  - find pathways : script fait à partir de celui de Florence (keggrest)
  - heatmap 
* **problèmes de dépendances de topgo et goprofile** : voir quel est exactement le problème (version R 3.4.1) et si changer le format des images (png) peut résoudre le problème (David et Florence).
* **visualize interactome** : créer une issue, fonctionne uniquement en local
* **communication** : prendre contact avec David Clements
* **formation** : définir le contenu de la formation (prise en main de Galaxy, utilisation proteore), le publique visé, les lieux de la formation et la date.
* **ProteomX** : définir une date de rencontre, 27/09/18 ou 02/10/18 ? 


# Monday, july 23th 2018 

* **source files** : vérifier l'origine des fichiers suivant : "result_nextprot.txt", "HPA.normal.RData", "HPA.rnaTissue.RData". Voir avec Florence pour les Rdata, [#86](https://github.com/ifb-git/ProteoRE/issues/86) pour le fichier nextprot.
* **pathview** : voir si la version v1.18.0 de KEGGREST disponible sur conda est suffisante (par rapport à la 1.20.0). Diviser l'outil en deux, un exploratoire pour voir les pathways les plus concernés par la liste d'ids entrés (keggrest) et un autre pour mapper les ids sur des pathways défini (pathview) en prenant en compte (ou pas) des données d'expression quantitative.
* **number of MS/MS observations in a tissue** : pre-process des fichiers source pour gagner du temps d'execution, actuellement trop long. Voir pour le faire directement à partir du data manager.
* **page d'acceuil proteore** : voir pour mettre les data sources dans le menu aide
* **release proteore** : mettre à jour "Filter by keywords or numerical value", "id_converter","top go", "go profiles", "cluster profiles" et "number of MS/MS observations in a tissue" en prenant la date comme numéro de version.
* **visualization charts** : tester ce qu'il est possible de faire, notamment au niveau des histogrammes.
* **visual_interactome** (outil de Lisa) : voir ce qu'il est possible de faire avec l'outil et répertorier les problèmes associés.

------

# Monday, July 9th 2018

* voir pour une méthode pérenne de versionning des outils
* **Pathview** : ajouter un message pour indiquer l'autocompletion des noms des pathways, voir pour passer en paramètre une valeur récupérée dans un loc file.
* **Topgo, goprofile** : Vérifier les ids à convertir et ajouter un message d'erreur lorque les ids ne sont pas ceux attendus.
* **peptide atlas** (number of MS/MS in a tissue) : mettre à jour l'outil (data table, locfile) avant de le mettre sur le toolshed
* **heatmap tool** : Yves et Florence doivent tester
* **visual_interactome** (outil de Lisa) : Voir pour régler les problèmes de dépendances.

------

# Monday, July 2th 2018

* **Cluster profiler** : créer un message d'erreur clair pour l'utilisateur lorsque les champs sont mal renseignés, plus particulièrement la colonne contenant les ids uniprotAC pour le jeux background.
* **mus musculus** : inclure le fichier ref mus musculus et adapter les intefaces des différents outils concernés
* **Pathview** : Inclure une étape intermédaire qui informe des pathways concernés par les ids entrés, ce qui permet d'avoir un aspect exploratoire du jeu de données testé (summary csv : liste des pathways contenant des ids d'intérêts).
* **nextprot id** : mettre à jour le fichier id_mapping contenant les ids nextprot (outil id_converter)
------

# Monday, June 25th 2018
* **data manager** : vérifier que la version de Lien est bien fonctionnelle, voir pour tester sur le futur fichier de ref d'ID_converter 
* **ID_converter** : Script pour génerer un nouveaux fichier de ref à partir de HUMAN_9606_idmapping.dat au lieu de HUMAN_9606_idmapping_selected.tab - [link](ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/idmapping/by_organism/)
* **Pathview** : corriger le problème de geneID non mappés sur les pathways KEGG (historique d'Yves), vérifier la convertion des uniprot ID vers les geneID, améliorer le code XML de façon générale : From_data_table etc
* **Proteomics differential analysis** : version précoce de heatmap sur dev migale, réalisé avec plotly et heatmaply dans R, corriger les problèmes de fichier sortis, actuellement il y a des problèmes avec le html et le jpg. 
* **documentation proteore.org** : sources utilisés, fréquence des majs, version banque etc : [issue_117](https://github.com/ifb-git/ProteoRE/issues/117)
* reprendre l'outil developpé par Lysa pour la visualisation d'interactome : [visualize_interactome](https://github.com/ifb-git/ProteoRE/tree/master/visualize_interactome)


------

# Tuesday, June 19th 2018

* data manager : developpement fini par Lien, à tester. Voir pour mettre à jour le fichier ref de id_converter
* Id_converter  : vérifier les ID nextprot sans équivalent avec uniprot. Voir pour mettre à jour le toolshed si nécessaire. Voir pour mettre à jour le fichier ref avec le data manager [#112](https://github.com/ifb-git/ProteoRE/issues/112)
* Pathview : changer les noms des dataset output. Mettre le fichier ref en .loc (à terme utiliser le data manager). Créer des tests locaux pour vérifier l'outil (Rscript + xml) avec planemo. [#115](https://github.com/ifb-git/ProteoRE/issues/115)
* volcanoplot et autres visualisations de données d'expression différentielles : Voir ce qu'il est possible de faire sur galaxy (exemple : Trackster (javascript )), Florence doit fournir des données pour tester. 
* Poser une date pour la formation ProteoRE à Grenoble en septembre/octobre.

------

# Monday, June 11th 2018

* data manager : developpement fini par Lien, à tester. A moyen terme, utilisation du data manager (mise à jour des fichiers de références pour les outils etc)
* Id_converter : Les fichiers ont été mis à jours : (ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/idmapping/by_organism/HUMAN_9606_idmapping_selected.tab, ftp://ftp.nextprot.org/pub/current_release/ac_lists/nextprot_ac_list_all.txt). Comparer les résultats de conversion d'Id en se basant sur le fichier mapping de nextprot : ftp://ftp.nextprot.org/pub/current_release/mapping/nextprot_geneid.txt .
* Pathview : mettre en place une première version de l'outil où l'utilisateur rentre le(s) pathway(s) d'intéret par nom ou id (ex : name : "Insulin resistance - Homo sapiens (human)", id : "hsa04931"). Par la suite, potentielle évolution en ajoutant un tableau de référence entre les geneID et les pathway pour rechercher automatiquement les pathways concernés par la liste de geneID rentrée par l'utilisateur (http://rest.kegg.jp/list/pathway/hsa).
* Use case : datasets (hepatic vs sain), voir pour la représentation dynamique d'expression différentielle sous forme de volcano plot interactif (graph dynamic, javascript).
* formation à Grenoble en septembre/octobre : prise en main de galaxy, tuto protéore etc. Voir pour poser une date.
------

# Monday, May 28th 2018

* github rights : solved by chmod -R 775 on .git/
* Id_converter : put it on proteore.org with the new version of the database and toolshed
* filter by keywords or value : [#109](https://github.com/ifb-git/ProteoRE/issues/109)
* number of MS/MS observed on a tissue (peptideatlas) : waiting for the data public policy agreement
* proteore perspective : new visualization tools for differential expressed data (volcano plot, heatmap, ...)

------

# Thursday, April 26th 2018

## Issues

* proteore.org site ranking and usage statistics [#106](https://github.com/ifb-git/ProteoRE/issues/106): proteore.org link on IFB website..

* Galaxy Data Management [#105](https://github.com/ifb-git/ProteoRE/issues/105) 
  * Update of R packages: 
    * Data packages: only updated data but same structure => no problem to update => generally once per year, or when there is big update
    * Other (functional) packages: test the tool with updated version, if problem, go back to old version
  * Databases: check CustomProDB tool (Admin menu -> Data -> Local data)
  * Add links of post-process issues to the table ([#93](https://github.com/ifb-git/ProteoRE/issues/93), [#86](https://github.com/ifb-git/ProteoRE/issues/86), [#85](https://github.com/ifb-git/ProteoRE/issues/55), [#20](https://github.com/ifb-git/ProteoRE/issues/20), [#13](https://github.com/ifb-git/ProteoRE/issues/13))
  * Peptide atlas: specific QUERY system instead of REST API

* Output format [#103](https://github.com/ifb-git/ProteoRE/issues/103)
  Unified to tabular

* Retrieve ms-based data from peptide atlas
  * Test peptide version
  * Source file building [#93](https://github.com/ifb-git/ProteoRE/issues/93): link to [#105](https://github.com/ifb-git/ProteoRE/issues/105) and close
  * Define names for 2 versions and user docs [#90](https://github.com/ifb-git/ProteoRE/issues/90)

* clusterProfiler: graphical output layout 

* goProfiles and topGO dependencies in dev-instance [#97](https://github.com/ifb-git/ProteoRE/issues/97): to test

* Pull request goprofiles to bioconda github [#89](https://github.com/ifb-git/ProteoRE/issues/89)
  * Anaconda channel owner: Lien => how to manage it
  * New version of goprofiles
  * Problem with CircleCI

* topGO: add proteome reference background by users [#62](https://github.com/ifb-git/ProteoRE/issues/62) => similar to clusterProfiler

* <test> block [#40](https://github.com/ifb-git/ProteoRE/issues/40): update for V1 tools and close

* Unable to enter number [#21](https://github.com/ifb-git/ProteoRE/issues/21): possible to fix galaxy source code and make pull request => not priority 

## Manuscript
Draft tool development process/method

------

# Friday, April 20th 2018

## Issues

### proteore Release 
* V1.0 progress : 
  * Tutorial Ok, some last modifications to perform (english…).
  * Proteore user owner of the tutorial. All members of the team can now modify the tuto pages
  * YV will contact Victoria (IFB) to see howto announce the v1.0
  * V1.0 released !! 

* Data Management :
   * Lien will study the data mangers to see if / how we can use it to distribute the data needeed by our tools.




# Monday, April 3d 2018

## Issues

### proteore Release 

* Workflow built by Yves -> Ok  ( https://github.com/ifb-git/ProteoRE/issues/76 ) :
    * Step 1 : import dataset
    * Stpe 2 : run workflow

### Reactome ( https://github.com/ifb-git/ProteoRE/issues/65 ) :
* Lien makes the mdoification and commit it to TS
* Lien trying to produce the file only when needed (after release)

### clusterProfiler ( https://github.com/ifb-git/ProteoRE/issues/101 )
* Component Ok
* Improve user doc section @ from submission (Flo). Once done, to update in TS
* Layout of the graph to be improved. *Non blocking*

### Tuto ( https://github.com/ifb-git/ProteoRE/issues/77 )
* Yves will write it as a ppt
* Lien will try to "convert it" in a Galaxy page

### galaxy usage :
* VL see how to transfer the rights to Yves

## Release communication :
* IFB (Victoria)
* Migazette
* Société Française de Protéomique


## Next steps :
* Update Policy : frequency, tools, docs
* David C. should be recruited on May 2nd
* Tow tools form Peptide Atlas to be prototyped https://github.com/ifb-git/ProteoRE/issues/102

# Monday, March 19th 2018

## Issues

* Add expression data to your protein list: there is 1 comment character "#" existing in file which caused missing information -> modified comment character when read file: OK
  * Check if we can define the comment character using regular expression "^#" or keep non comment character 

* ID Converter: truncated output -> modified quote character in read file function: OK

* New component Retrieve MS-based information (Peptide Atlas): OK
  * Update source files: not all information from Peptide Atlas is available in Nextprot -> query from Peptide Atlas (once per year)
  * Update script based on updated source files
  * Update user doc

* Add Mucilli and Bredberg dataset to shared data proteore.org: Done

* Issue of shared data permission: OK ? 

## Proteore.org

To be updated after Yves's tests 

## Near future issues

* Create Galaxy page for tutorials

* Galaxy data manage

***

# Monday, March 12th 2018

## Proteore.org infrastructure: 
- Activate "impersonate user" to facilitate history sharing for admin -> done

## Tools

- Issue #83 : fixed on the dev. To test and validate (Yves) before deployment (Lien)
- Issue #82 : small changes on legend, default … -> LN
## Homepage & Logo 
- Change homepage point 2 of user registration that mention taht a mail will be sent when an account is created. ->VL
- Lien suggest a modification for the Proteore Logo -> she makes a proposition

## Workflow & Tutorials
- Change Lacombe's file name (remove _OK) -> Done
- Give Yves  modification rights on the data library -> Done
- Add Jvenn example files (Lien)

- Workflow & Tutos in progress

 Proteore.org freeze : **TODAY**
As son as it is freezed, Yves will construct workflow & tutorials.

# Other points :
- retrieve  expression from HPA : component speciefed, developped & deployed on dev. Once validated by Yves; can be deposited on TS and deployed on proteore.org #71 
- Peptide Atlas : Yves will send spec this week (new issue)

- database update policy :
  - #84 mention database version in ech tool
  - What policy for database update ? Frequency ? Test the procedure for Nextprot & Uniprot. How to automatize ?


***


# Monday, March 5th 2018

## Proteore.org infrastructure: OK

## Tools

* goProfiles: bugs -> check packages version
* Reactome: add in help section the explaination of invalid IDs file
* Tools for biomarker selection
  * Retrieve info from HPA #71
  * Retrieve info from nextprot
  * Retrieve info from Peptideatlas 

* Tool panel: organise section and sub-section #73

* Change component's name -> update ToolShed  

## Homepage & Logo 

-> Yves's document

## Workflow & Tutorials

-> When proteore.org tools are stable

***

# Wednesday, February 28th 2018

## proteore.org Galaxy instance tools setup 

* topGO execution error -> session info from dev and proteore instance
* expression levels by tissue .loc file setup
* upload clusterProfiler to ToolShed 

* install tools from GalaxyP
* reorganise tool's sections
* users: allow anonymous users with limit 

## Training & Tutorials

* build galaxy pages
* put Maud's dataset to shared data

## Biomarker selection 

* peptide atlas component: after proteore release

***

# Monday, November 27th 2017

## ToolShed update

* 6 components available on Main ToolShed under proteore user name
* Add to old repositories' description the links to proteore's 

## Other 

* IDconverter source file creation: sync on migale server -> modify ID Converter component to fit with it
* New component "Selection and Annotation HPA": level and reliability options are required 
* How to manage with .loc file in ToolShed/GitHub
* Lisa updated topGO -> ToolShed
* Change test-data of Jvenn by biological data 

***

# Monday, November 6th 2017

## ToolShed update

* Components content are ready to upload to ToolShed
  * [#26](https://github.com/ifb-git/ProteoRE/issues/26): Added an option for removing duplicated entries in input of goProfiles component
  * [#49](https://github.com/ifb-git/ProteoRE/issues/49): If Reactome curl returns non-json result, print error message to output file
* TODO: 
  * validate components name as the name of repositories are unable to change
  * test Expression from RNAseq/ab-based data component [#56](https://github.com/ifb-git/ProteoRE/issues/56)

## Version 1 milestone (date goal : end of november)

* [#55](https://github.com/ifb-git/ProteoRE/issues/55): Automize creating and updating source file for ID Converter component 
  * Source files have no headers: check if the number of columns is correct (22 columns) and check the format of some columns that have special format (GO, ENSG,...)
* [#57](https://github.com/ifb-git/ProteoRE/issues/57): New component "Selection and annotation by tissue expression (HPA)"
* [#54](https://github.com/ifb-git/ProteoRE/issues/54): Interactive tours
  * An update of migale's Galaxy is planned this week
  * Check again the jQuerySelector method
  * Ask the Galaxy community

## Other points

* Sub-section of Tool section in Galaxy interface
  * Remove all the section to see if the interface changes 
  * Discuss with Sandra
* Discuss with Lisa about the plan of her components

***

# Wednesday, October 25th 2017

## Planification

### New milestone: ToolShed update (03/11/2017)

* General issues (will remain opened for new components and updates)
  * [#40](https://github.com/ifb-git/ProteoRE/issues/40): Add tests block for each components
  * [#43](https://github.com/ifb-git/ProteoRE/issues/43): License and copy right
  * [#52](https://github.com/ifb-git/ProteoRE/issues/52): ToolShed

* Issues to be solved
  * [#26](https://github.com/ifb-git/ProteoRE/issues/26): GOprofiles: remove duplicated entries
  * [#27](https://github.com/ifb-git/ProteoRE/issues/27): GOprofiles dependencies
  * [#49](https://github.com/ifb-git/ProteoRE/issues/49): Link2reactome: error when web-service is unavailable
  * [#40](https://github.com/ifb-git/ProteoRE/issues/40): Add tests block for each components   


### New milestone: Version 1  (date to plan after "TS update" milestone)
#### New component: Selection and annotation by tissue expression HPA 

#### Interactive tours  (to be planned after TS update milestone)

### Other issues to plan

* To be discussed 
  * [#55](https://github.com/ifb-git/ProteoRE/issues/55): Create ID converter source file

* Related to Lisa
  * [#12](https://github.com/ifb-git/ProteoRE/issues/12): topGO: GUI 
  * [#14](https://github.com/ifb-git/ProteoRE/issues/14): Visualization
  * [#41](https://github.com/ifb-git/ProteoRE/issues/41): plug-in (visualization) works on local instance but not on migale

* Other enhancement
  * [#20](https://github.com/ifb-git/ProteoRE/issues/20): ID converter: map other species ID
  * [#13](https://github.com/ifb-git/ProteoRE/issues/13): for components using Annotation package: add more species
  * [#21](https://github.com/ifb-git/ProteoRE/issues/21): Numerical input fields
  * [#23](https://github.com/ifb-git/ProteoRE/issues/23): Jvenn display %
  

***

# Wednesday, October 10th 2017
LN, VL, YV, FC

## Components specifications
* Divide tools into different sub-sections 
* Modify titles according to [Yves's doc](https://bioproj.cea.fr/redmine/projects/proteore/repository/files/raw/Use_Cases_ProteoRE/ProteoRE_UC1_Tools_Title_Proposal.docx)
* Divide Retrieve info from public databases into separated tools for each database
  * Update the one of HPA (Yves'll add more details via Git issue)
* Remove component Filter your protein using HPA
* Upload ready components to ToolShed using Proteore username

## Technical points
* topGO & goProfiles
  * test dependencies again in mac os platform
  * fix topGO's test
* Interactive tours: test in fresh galaxy 
* ID Converter: 1 to many IDs -> note in help section 

***

# Tuesday, October 3rd 2017
LN, VL, YV, FC, .

## Technical points
Yves tested the tools with a larger dataset (~5000 proteins)
* **ID Converter**
  * Got all "NA" as results: problem of defining input ID type
    * update help section: add example of ID for each options, warn users in case they got this problem, they should check if the input ID type are the right one
    * print warning message to output console
  * Automatically update the source files 
  * Near future: add more organisms

* **Link2reactome**
  * Error from Reactome web service: catch the error and print error message to users

* **Get Data**
  * Yves validated the tool
  * To be deployed to the ToolShed

* **Toolshed**
  * Create proteore user: Valentin did
  * Create new repos: 
    * with tag "proteore" in title
    * owner: proteore
    * define new name, description of tools (repos)
  * In old repos, announce the right repos and link to them

* **Tool dependencies**
  * update in git issues

* **Interactive tours**
  * Use Maud's dataset for tours (Jvenn)

* **proteore website**

  Yves did modify the text

* Plan meeting in Grenoble ~6-7/11/17

***

# Monday, September 25th 2017
LN, VL, YV, FC

## General dicussion
**Feedback from HUPO**
* Yves starts the meeting by congratulating all the participants in the project, and more particularly Lien, for having achieved Hupo deadline. This is a great milestone for our project ! 
* Good perception of the poster. Somme people interested 
* There are still some bugs to be fixed (YV write issues)

**Technical points - TODO**
* **Get Data** component (Retrieve information from public database)
  *  Keep Lisa's version, verify the output file

* **Tools dependencies**
    * **goprofiles**: dependency problem (https://github.com/ifb-git/ProteoRE/issues/27). Platform (Max OS X) specific and related to Conda. LN will work with Valentin Marcon and Olivier Inizan (Migale) to solve it.
    * Create **topGO** dependencies

* **Interactive tours**
    * See if boxes position has been fixed by Galaxy's last update
    * Try the Firefox plugin for easy tours building https://addons.mozilla.org/en-US/firefox/addon/galaxy-tour-builder/
    * How to distribute tours to others ? Is there a section for that in the TS ?
    
    -> Make a memo to Grenoble about those different questions, propose an organization to buimld (define content and produce) interactive tours.

* **ToolShed**

* **Toolshed repository name and author**
    * **Name**: cannot be changed if it is cloned -> contact toolshed adminstrators to ask for modifications
    * **Author**: create proteore as user and add it as an author (change ownership if possible)

* **Proteore website**: YV will modify the text

***

# Monday,September 18th 2017
LN, VL
## General discussion   
**Deadline for HUPO reached** :
* [**Components deposited in main toolshed**](https://toolshed.g2.bx.psu.edu/repository/browse_repositories_by_user?user_id=ddb07451013141e7) , except get_data (need formal validation) and mapping on interactome (not in this milestone)
* Components deployed on Migale Galaxy production instance, under the "Proteore" section

**Problems/ issues that still need to be resolved :**
* Goprofiles conda packaging (Mac platform specific problem for biobase dependency)  
* get_data component validation
* description of the components in the TS still need polishing : add [proteore] tags, add a readme file wih the acknowledgements, … See [#43](https://github.com/ifb-git/ProteoRE/issues/43) 

***

# Monday,September 4th 2017
LN,VL,YV,FC
### General discussion   
* **Galaxy GUI**: Put all components together in ProteoRE section
* **Github**: Merged components from different branches into master
* **Add tests for each component** [#40](https://github.com/ifb-git/ProteoRE/issues/40) except from:  
    * MApping on an interactome  
    * Get Data

### TODO  
* **ID mapping**: use Uniprot source file instead of neXtprot [#20](https://github.com/ifb-git/ProteoRE/issues/20), [#38](https://github.com/ifb-git/ProteoRE/issues/38), [#39](https://github.com/ifb-git/ProteoRE/issues/39)
    * Yves checks how he achieved the source file to find an automatic way for future update.  
* **Get Data**: merge components "Filter your data with HPA information" and "Retrieve information from public databases" into Get Data component [#29](https://github.com/ifb-git/ProteoRE/issues/29), [#36](https://github.com/ifb-git/ProteoRE/issues/36)
* **Visualization plugin**  
    * Test with other Galaxy instance  
    * Valentin will discuss it with Galaxy and other administrators team 
* Test components (issues tagged ToTest and others) 
* Check ToolShed license, author and other policies
* Provide users the version, date...of reference data using in each components
* **Webpage**: proteore.org for basic information and contact, components to be deployed into migale's production Galaxy

**Yves will have a talk in Germany this October**

### Next technical meeting  
Next technical meeting will be at 9h30 11/09/17.