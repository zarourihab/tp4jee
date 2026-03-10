TP 4 : Hibernate
Ce TP montre comment modéliser des entités avec JPA, gérer les relations entre entités, et persister les données en utilisant Hibernate.

L’approche DAO permet un accès aux données standardisé et réutilisable.

La configuration Hibernate simplifie la gestion de la base et la génération automatique des tables.

Ce TP constitue une base solide pour développer des applications Java modulaires et extensibles avec Spring et Hibernate
1. Création de l’interface DAO générique

Une interface générique IDao<T> a été définie pour standardiser les opérations CRUD :

Création, suppression et mise à jour des objets.

Recherche par identifiant et récupération de tous les objets.

But : Fournir une couche d’accès aux données réutilisable pour toutes les entités.

2. Définition des entités JPA

Entité Machine :

Contient des attributs tels que id, ref, dateAchat et une relation vers Salle.

Utilise des annotations JPA pour gérer la persistance :

@Entity, @Id, @GeneratedValue pour l’identifiant.

@Temporal pour la gestion des dates.

@ManyToOne pour la relation avec Salle.

@NamedQuery et @NamedNativeQuery pour des requêtes prédéfinies.

But : Représenter les machines et leur date d’achat dans la base de données.

Entité Salle :

Contient des attributs comme id et code.

Déclare une relation avec plusieurs machines (@OneToMany).

Le fetch est défini à EAGER pour récupérer immédiatement les machines associées.

But : Représenter une salle pouvant contenir plusieurs machines et gérer les relations entité/entité.

<img width="1920" height="900" alt="Capture d&#39;écran 2026-03-10 012216" src="https://github.com/user-attachments/assets/5c7cb7d9-d6f0-44e0-aea6-8a0179f7626e" />

<img width="1920" height="1080" alt="Capture d&#39;écran 2026-03-10 012416" src="https://github.com/user-attachments/assets/e64e1d65-f301-4053-8eff-831ba5d55a35" />

<img width="1920" height="1080" alt="Capture d&#39;écran 2026-03-10 012401" src="https://github.com/user-attachments/assets/00e51e91-8091-4be8-b492-9f95c6cbcc8a" />

<img width="1920" height="1080" alt="Capture d&#39;écran 2026-03-10 012354" src="https://github.com/user-attachments/assets/f31abd7e-b673-466d-8c54-cbca3e0df5ca" />

**<img width="1920" height="1080" alt="Capture d&#39;écran 2026-03-10 012340" src="https://github.com/user-attachments/assets/3123564e-f902-4f13-9a3e-3bbe40f7cf64" />

<img width="1920" height="1080" alt="Capture d&#39;écran 2026-03-10 012332" src="https://github.com/user-attachments/assets/2eb2ce04-c914-45e3-bbf4-6d14d49ec6a2" />
