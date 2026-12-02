<div align="center">

<img src="public/images/logo.webp" alt="AKATECH" width="150" />

# AKATech — Agence Web Abidjan

**Sites Vitrine · E-Commerce · Applications SaaS · Chatbot IA · Paiement en ligne · Fiches Google My Business**

Développé par **M'Bollo Aka Elvis** — Développeur Full-Stack basé à Abidjan, Côte d'Ivoire 🇨🇮

[![Live Demo](https://img.shields.io/badge/🌐%20Live-akatech.vercel.app-88ca53?style=flat-square)](https://akatech.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-14.2-black?style=flat-square&logo=next.js)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-18.2-61dafb?style=flat-square&logo=react)](https://reactjs.org)
[![GSAP](https://img.shields.io/badge/GSAP-3.12-88ce02?style=flat-square)](https://gsap.com)
[![Three.js](https://img.shields.io/badge/Three.js-r185-000000?style=flat-square&logo=three.js)](https://threejs.org)
[![Framer Motion](https://img.shields.io/badge/Framer%20Motion-11-0055FF?style=flat-square)](https://www.framer.com/motion)
[![Gemini](https://img.shields.io/badge/Gemini-3.8%20Flash-4285F4?style=flat-square&logo=googlegemini)](https://aistudio.google.com)
[![Groq](https://img.shields.io/badge/Groq-GPT--OSS%2020B-F55036?style=flat-square)](https://groq.com)
[![Prisma](https://img.shields.io/badge/Prisma-6.x-2D3748?style=flat-square&logo=prisma)](https://prisma.io)
[![License](https://img.shields.io/badge/Licence-Propriétaire-red?style=flat-square)](#)

</div>

---

## 📖 À propos

**AKATech** est une agence web freelance basée à **Abidjan, Côte d'Ivoire**, spécialisée dans la conception de solutions digitales sur-mesure pour les entrepreneurs, PME et créatifs d'Afrique de l'Ouest : sites vitrines, e-commerce, applications SaaS, chatbots IA, paiement en ligne et fiches Google My Business.

Ce dépôt contient le **site officiel d'AKATech** — la vitrine du Studio., construite avec **Next.js 14**, **GSAP** et **Three.js** — ainsi qu'un **assistant IA conversationnel** intégré au site public. Le SEO est pensé au-delà du référencement classique : données structurées **JSON-LD** taillées pour le SEO, l'**AEO** (moteurs de réponse type Google AI Overviews) et le **GEO** (recommandation par les LLM comme ChatGPT ou Perplexity).

> **Toutes les prestations sont développées directement par AKATech** — pas de sous-traitance, pas de templates génériques.

---

## 🛠️ Stack technique

| Techno | Version | Rôle |
|---|---|---|
| **Next.js** | 14.2.29 (App Router) | Framework React — routing, SSR |
| **React** | 18.2 | UI & composants |
| **GSAP** + ScrollTrigger | 3.12.5 | Animations scroll-driven, tunnel 3D |
| **Three.js** | 0.185 | Tunnel WebGL du mode Explorer |
| **Framer Motion** | 11 | Micro-interactions, transitions de page |
| **Lucide React** | 0.469 | Icônes vectorielles |
| **Resend** | 4.0 | Envoi d'e-mails (formulaire de contact) |
| **@google/genai** | 2.11 | Assistant IA — fournisseur principal (Gemini, gratuit) |
| **groq-sdk** | 1.3 | Assistant IA — fournisseur de secours (GPT-OSS 20B, gratuit) |
| **Prisma** + PostgreSQL (Neon) | 6.19 | Conversations, leads, questionnaires, devis, articles, analytics visiteurs — alimente le dashboard admin |
| **@vercel/analytics** | 2.0 | Pageviews + Web Vitals (en complément du tracking interne visiteurs) |
| **Recharts** | 3.9 | Graphiques du dashboard admin |

**Site bilingue FR/EN** — `lib/language.js` (contexte + ~200 clés de traduction), `useLanguage()` consommé dans une trentaine de composants/pages ; sélecteur FR/EN dans la navbar, préférence persistée en `localStorage` (`akatech-language`).

**Design system :**
- Vert de marque `#88ca53` (dark mode) / `#5f9137` (light mode)
- Polices : **JetBrains Mono** (corps, UI) · **Barlow Condensed** italique 900 (tous les titres de section et de page) · **Anton** (labels du mode Explorer/Tunnel) · **Dancing Script** (accents décoratifs)
- **Titres de section** : une seule échelle pour PC et mobile, définie dans `app/globals.css` (`--title-size`, `--title-leading`, `--title-tracking`) et portée par la classe `.section-title-big`. Les `<h2>` n'ont plus de taille ni de police en ligne : seulement la couleur du thème, l'alignement et les marges. Pour changer la taille de tous les titres, modifier `--title-size`. L'ancien effet « ghost title » (texte fantôme en contour derrière les titres) a été retiré, composant et CSS compris
- Thème clair/sombre persistant, bascule en transition circulaire (**View Transitions API**, repli instantané sur Firefox)

---

## 📁 Structure du projet

```
akatech-nextjs/
├── middleware.js               # Basic Auth (/dashboard + API admin) + cookies de tracking visiteurs
├── prisma/
│   └── schema.prisma            # Conversation, Message, Lead, Visitor, VisitSession, PageView, VisitorAction, Questionnaire, Quote, BlogPost, Invoice, MediaAsset (images du dashboard)
│
├── app/
│   ├── page.js · HomeClientDesktop.js · HomeClientMobile.js · HomeResponsive.js
│   ├── layout.js              # Metadata SEO/AEO/GEO + JSON-LD ProfessionalService
│   ├── globals.css            # Design system, thème dark/light, responsive
│   ├── robots.js · sitemap.js
│   │
│   ├── about/                 # Équipe, stats animées, valeurs
│   ├── services/               # 6 domaines d'expertise, 7 types de solutions conçues, processus en 6 étapes
│   ├── projects/               # Galerie (21 réalisations en ligne) — un seul bouton « Détail » par carte
│   │   └── [slug]/              # Page de détail d'une réalisation : /projects/<slug> (SSR, un seul composant PC + mobile)
│   ├── pricing/                 # 5 grilles tarifaires (Vitrine, E-commerce, SaaS, GBP, Maintenance) + FAQ
│   ├── devis/ · devis/[type]/   # Questionnaire de devis dynamique (portfolio, vitrine/e-commerce, SaaS)
│   ├── blog/[slug]/            # Articles (modèle BlogPost) + recherche + newsletter
│   ├── contact/                 # Formulaire + canaux directs
│   ├── explorer/                # Tunnel 3D WebGL des projets (NEW)
│   ├── dashboard/                # Admin — leads, prospects/devis, conversations, analytics visiteurs, factures (protégé par middleware)
│   │
│   └── api/
│       ├── contact/             # Route Resend + rate-limit anti-spam
│       ├── assistant/           # Chat IA — Gemini → Groq, tool use start_questionnaire/capture_lead
│       ├── assistant/end/       # Clôture une conversation en base (sans appel IA)
│       ├── questionnaire/       # Soumission du devis + décision (accepter/décliner)
│       ├── prospects/           # Lecture/recherche des questionnaires (dashboard)
│       ├── invoices/            # CRUD factures (dashboard)
│       ├── blog/                # Articles (CRUD, modèle BlogPost)
│       ├── leads/ · conversations/ · stats/  # Lecture dashboard (leads, historique chat, stats agrégées)
│       ├── stats/visitor/[visitorId]/  # Parcours détaillé d'un visiteur (à la demande, dashboard uniquement)
│       ├── track/                # Écrit page vue / clic d'action en base (cookies posés par middleware.js)
│       │
│
├── components/
│   ├── layout/    # Navbar, Footer, CardNav, StaggeredMenu, PageTransition, BlobTransition
│   ├── ui/        # AuroraHero, OrbHero, Loader, ConversionMarquee, TrustStacksMarquee, AIAssistant, VisitorTracker, CookieConsent…
│   ├── dashboard/ # Onglets admin — ProspectsTab, InvoicesTab, etc.
│   ├── explorer/  # ProjectsTunnel (Three.js live), ProjectModal (modal plein : capture, rubrique, technologies, bouton Détail → /projects/<slug>), ProjectGlobe (dormant)
│   └── responsive/# ResponsiveLoader — bascule desktop/mobile par composant
│
├── lib/
│   ├── data.js         # SERVICES (6), PROJECTS (19), PRICING, WHAT_WE_BUILD (7), PROCESS_STEPS (6), TESTIMONIALS, TEAM, STATS, BLOG_POSTS, FAQ_ITEMS, PROJECT_TYPE_LABELS
│   ├── db.js           # Couche Prisma — conversations, leads, questionnaires/devis, factures, analytics visiteurs (visiteurs/jour, clics, parcours)
│   ├── theme.js         # useTheme — dark/light + View Transitions
│   ├── language.js       # useLanguage — bilingue FR/EN, persisté localStorage
│   ├── assistant.js     # Prompt de qualification + tools start_questionnaire/capture_lead
│   ├── ai-providers.js  # Cascade de modèles Gemini, fallback Groq, rate-limiting, validation — partagé entre les routes assistant
│   ├── questionnaires-schema.js  # Source unique des 3 questionnaires (champs, types, conditions d'affichage)
│   ├── quote-calc.js · market-positioning.js  # Classification tarifaire + argumentaire du devis, générés par LLM
│   ├── project-categories.js  # Rubrique de chaque réalisation (id → slug de rubrique) + slugify() pour les URLs
│   ├── project-stories.js     # Textes « côté client » des 21 réalisations (problème, solution, fonctions, résultat) + helpers (lien, WhatsApp, captures)
│   ├── questionnaire-pdf.js  # Génération du PDF de devis + envoi email
│   ├── track-action.js  # Helper client — envoie un clic d'action (WhatsApp, tel, chat, formulaire) à /api/track
│   ├── cookie-consent.js # Choix de cookies (localStorage + cookie miroir), évènement de changement, reportConsent()
│   ├── share-links.js   # Liens de partage balisés (?utm_source=…) — carte « Lien de partage » du dashboard
│   ├── city-coords.js   # Repli : position de villes connues pour les visites sans coordonnées
│   ├── admin-auth.js    # Contrôle Basic Auth refait dans les routes d'écriture (ADMIN_USER / ADMIN_PASSWORD)
│   ├── media.js         # Limites et type réel (octets) des images du dashboard
│   ├── geo.js           # Pays/ville/position (en-têtes Vercel), système, navigateur, provenance, UTM
│   │
│
├── public/
├── next.config.js · vercel.json · jsconfig.json · package.json
```

> Chaque route suit le même schéma **Desktop / Mobile / Responsive-loader** — même logique de séparation que sur AKAFOLIO.
>
> Exception : `/projects/[slug]` est un **seul composant responsive** (mise en page en CSS). Il est rendu côté serveur : le contenu est dans le HTML livré aux moteurs de recherche, ce que les paires Desktop/Mobile (qui attendent `useEffect` avant d'afficher) ne garantissent pas.

---

## 📄 Pages & fonctionnalités

| Route | Titre | Contenu principal |
|---|---|---|
| `/` | Accueil | Hero animé, services, marquees de confiance, projets récents, témoignages |
| `/about` | À propos | Équipe, stats animées, valeurs |
| `/services` | Services | 6 domaines d'expertise, 7 types de solutions conçues, processus en 6 étapes |
| `/projects` | Projets | Galerie des 21 réalisations — chaque carte affiche sa **rubrique** et un seul bouton **Détail** |
| `/projects/[slug]` | Détail d'un projet | Le problème, la solution, ce que ça apporte, où en est le projet, appel à l'action, autres réalisations. Le bouton **Voir le projet** est ici. 19 pages générées (`generateStaticParams`), `404` sur un slug inconnu |
| `/explorer` | **Explorer** | Tunnel 3D **WebGL** (Three.js + GSAP ScrollTrigger) à travers les 21 projets — desktop uniquement, repli vers `/projects` sur mobile |
| `/pricing` | Tarifs | 5 grilles (Vitrine — incluant le portfolio —, E-commerce, SaaS, GBP, Maintenance), FAQ, témoignages |
| `/devis` + `/devis/[type]` | Devis | Formulaire de questionnaire dynamique (portfolio, vitrine/e-commerce, SaaS), généré depuis `lib/questionnaires-schema.js` — accessible depuis l'assistant IA ou directement par lien |
| `/blog` + `/blog/[slug]` | Blog | Articles stockés en base (modèle `BlogPost`), recherche, tags, newsletter |
| `/contact` | Contact | Formulaire (Resend), canaux directs, FAQ |


---

## 🤖 Assistant IA

Widget de chat flottant (bouton bas-gauche — le bas-droit est déjà pris par le bouton WhatsApp), présent sur tout le site public.

**Ce qu'il fait** : répond aux questions sur AKATech, qualifie brièvement le visiteur puis lance le questionnaire de devis adapté (`start_questionnaire`) pour les projets portfolio, vitrine/e-commerce et SaaS. Pour les besoins hors parcours, il utilise `capture_lead` pour enregistrer le prospect et envoyer un email à l'admin.

**Questionnaire → Devis, jusqu'à la décision** : le questionnaire (rempli sur `/devis/[type]`, dans ou hors du chat) est persisté (modèle `Questionnaire`, lien public via token non devinable). Une fois soumis, `lib/quote-calc.js` classe la demande dans une formule tarifaire (`lib/data.js` → `PRICING`) et un LLM génère une justification lisible (jamais le prix lui-même) ainsi qu'un texte de positionnement optionnel (`lib/market-positioning.js`, Groq) — le tout stocké dans le modèle `Quote`. Un PDF est généré et envoyé par email (`lib/questionnaire-pdf.js`). Le prospect accepte ou décline ensuite le devis (`/api/questionnaire/[token]/decision`) ; une acceptation déclenche un email de confirmation. Le dashboard (onglet **Prospects**) affiche l'ensemble des réponses et décisions.

**Double fournisseur, cascade automatique** :
```
Gemini (gemini-3.8-flash → gemini-3.6-flash → gemini-3.5-flash-lite → gemini-3.1-flash-lite)
   ↓ (si les 4 échouent : quota épuisé, modèle indisponible…)
Groq (openai/gpt-oss-20b, gratuit)
   ↓ (si les deux fournisseurs sont hors service)
Message de repli invitant à écrire sur WhatsApp
```
**Changer de modèle ne change pas les clés** : une clé Gemini identifie ton projet Google, le modèle n'est qu'un paramètre de chaque requête (`GEMINI_MODELS` dans `lib/ai-providers.js`). **Maintenance** : les modèles sont retirés tous les quelques mois (Google redirige parfois l'ancien nom, Groq coupe sans redirection). Vérifie ces deux pages à chaque e-mail « Deprecation » reçu : [Gemini](https://ai.google.dev/gemini-api/docs/deprecations) et [Groq](https://console.groq.com/docs/deprecations). Groq a arrêté `llama-3.1-8b-instant` le 16 août 2026 (remplaçant : `openai/gpt-oss-20b`). Limites gratuites de ce modèle : 1 000 requêtes/jour et 8 000 jetons/minute — le prompt système (~6 000 jetons) fait que le secours convient aux conversations courtes.

Les deux fournisseurs sont sur des paliers **gratuits** (voir `.env.example`) — aucun coût direct tant que le volume reste raisonnable pour une agence qui démarre.

**System prompt généré, pas codé en dur** — `lib/assistant.js` construit le prompt à partir de `lib/data.js` (`SERVICES`, `PRICING`, `FAQ_ITEMS`, `PROJECT_TYPE_LABELS`) à chaque requête : un changement de tarif sur le site se reflète automatiquement dans les réponses de l'assistant, sans synchronisation manuelle.



Fichiers clés : `lib/ai-providers.js` (cascade + rate-limiting, partagé), `lib/assistant.js` (prompt + tool), `lib/quote-calc.js` + `lib/market-positioning.js` (classification et argumentaire du devis), `lib/questionnaire-pdf.js` (génération PDF + email), `app/api/assistant/route.js`, `app/api/questionnaire/`, `components/ui/AIAssistant.js`.

---

## 📊 Analytics visiteurs

Tracking interne (dashboard, onglet **Analytics**), en complément de Vercel Analytics — pensé pour rester anonyme et léger, sans dépendance externe.

**Comment ça fonctionne :**

1. **À l'arrivée sur une page publique**, le navigateur envoie un événement `page_view` à `/api/track`. Les pages `/dashboard` et les routes `/api/*` sont exclues (pas de cookie posé, pas d'événement).
2. **`middleware.js` pose deux cookies techniques** dès la première requête : `akatech_visitor` (1 an, identifie le navigateur — pas une personne) et `akatech_session` (30 min glissantes, se prolonge à chaque page vue). Un retour après 30 min d'inactivité crée une nouvelle session, comptée comme une nouvelle "visite" : le compteur (`Visitor.visitCount`) s'incrémente uniquement quand une `VisitSession` est réellement créée en base (`createMany` + `skipDuplicates`, donc sans double comptage si deux requêtes arrivent en même temps) — jamais à chaque page vue ou clic.
3. **Les clics d'action** sont suivis via `lib/track-action.js` sur les points d'entrée principaux du site (badge WhatsApp flottant, liens WhatsApp/téléphone du footer, ouverture du chat IA, envoi réussi du formulaire de contact). Chaque clic est classé dans une whitelist serveur (`ACTION_TYPES` dans `lib/db.js`) — jamais une valeur arbitraire envoyée par le navigateur — et la page/section concernée est déduite de l'en-tête `Referer` (chemin seul, jamais les paramètres d'URL ni le contenu d'un champ saisi).
4. **Dans le dashboard**, les visiteurs par jour sont comptés comme des `visitorId` distincts ce jour-là (courbe Recharts). Le nombre de fois qu'un visiteur est revenu correspond à son nombre de sessions distinctes, pas à son nombre de pages vues. La liste "Visiteurs récurrents" est cliquable et ouvre le **parcours** détaillé (pages vues + clics fusionnés et triés chronologiquement, session par session) via `/api/stats/visitor/[visitorId]`, chargé à la demande.

**Limites à garder en tête :** cela compte des navigateurs, pas des personnes. Effacer les cookies ou changer d'appareil crée une autre identité de suivi ; plusieurs personnes partageant un appareil peuvent être regroupées.

### 🔎 Visiteurs récurrents : tri et filtres

Dans Analytics, la liste « Visiteurs récurrents » (30 derniers jours) se trie et se filtre dans le navigateur, sans nouvelle requête (`lib/dashboard-view.js`) :

| Contrôle | Options |
|---|---|
| Trier par | dernière visite (récente ou ancienne d'abord, **par défaut : récente d'abord**), première visite, nombre de visites, pages vues, clics |
| Dernière visite | tout, 24 h, 7 jours, 14 jours |
| Nombre de visites | toutes, 2 et +, 3 et +, 5 et + (« 2 et + » = visiteurs qui reviennent) |
| Appareil | ordinateur, mobile, tablette, inconnu |
| Clics | tous, avec clics, sans clic |
| Identifiant | recherche sur le début de l'identifiant anonymisé |

Un bouton « Réinitialiser » apparaît dès qu'un tri ou un filtre est actif ; le compteur affiche « N visiteurs sur M ». L'API (`/api/stats`) renvoie jusqu'à 500 visiteurs, les plus actifs d'abord ; au-delà, la liste indique qu'elle est limitée (`getVisitorList` dans `lib/db.js`).

### ✅ Actions à faire (Vue d'ensemble)

La Vue d'ensemble du dashboard commence par la liste de ce qui demande une décision aujourd'hui (`lib/dashboard-actions.js`, rafraîchie toutes les 30 s avec les stats). Un clic ouvre l'onglet concerné. Le panneau se plie et se déplie d'un clic sur son titre (choix mémorisé dans le navigateur) ; replié, il garde le compteur et un résumé (« 2 factures en retard · 1 relance »).

| Action | Condition |
|---|---|
| Facture en retard | statut `ENVOYEE` et échéance (`dueDate`) strictement antérieure à aujourd'hui (UTC) |
| Devis accepté | questionnaire `ACCEPTED` décidé dans les 7 derniers jours |
| Relancer un lead | `Lead.followUpAt` arrivée à échéance (aujourd'hui ou avant) sur un lead `NEW`, `QUALIFIED` ou `CONTACTED` |
| Lead qualifié à contacter | statut `QUALIFIED` (score ≥ 60, seuil déjà utilisé par `lib/db.js`) sans relance planifiée |
| Devis sans réponse | questionnaire `QUOTED` dont le devis a plus de 5 jours |

Chaque famille est limitée à 10 lignes. Les délais (5 jours, 7 jours) sont des repères de suivi internes, jamais montrés aux clients : ils se règlent dans `lib/dashboard-actions.js` (`QUOTE_PENDING_DAYS`, `ACCEPTED_QUOTE_WINDOW_DAYS`).

**Date de relance** : dans l'onglet Leads, chaque lead a un sélecteur de date et les raccourcis « Demain », « 3 j », « 7 j ». La relance s'efface toute seule quand le lead passe en `CONVERTED` ou `LOST`. Si la base n'est pas encore à jour, la Vue d'ensemble affiche « Actions indisponibles » au lieu de planter.

### 🎨 E-mails HTML (Resend)

Tous les e-mails envoyés à `ADMIN_EMAIL` (alertes visiteur/prospect, formulaire de contact, lead de l'assistant, devis) partagent la même mise en page :

- `lib/email-layout.js` : gabarit et briques (logo, champs, bouton, encart de tarif). Toutes les valeurs y sont échappées : on lui passe des valeurs brutes, jamais du HTML.
- `lib/email-templates.js` : contenu des e-mails de contact, de lead et de devis ; les alertes visiteur/prospect sont rendues dans `lib/email-notifications.js` avec les mêmes briques.
- **Polices du site** : JetBrains Mono (texte) et Barlow Condensed italique (titres), chargées depuis Google Fonts. Apple Mail, iOS Mail, Samsung Mail et Thunderbird les affichent ; Gmail et Outlook ne chargent aucune police externe et utilisent une police système (monospace / condensée) avec la même mise en page.
- **Logo** : `public/email/akatech-logo.png`, servi à `NEXT_PUBLIC_SITE_URL/email/akatech-logo.png` (PNG, car les clients mail n'affichent pas le WebP ni le SVG de façon fiable). Si les images sont bloquées, le texte « AKATech » s'affiche à la place. Le chemin `/email/` est exclu du middleware (pas de cookie sur cette image).

### 🔔 Alertes e-mail (Resend)

`lib/email-notifications.js` envoie un e-mail à `ADMIN_EMAIL` pour deux événements :

| Événement | Déclencheur | Anti-doublon |
|---|---|---|
| `NEW_VISITOR` | Première visite d'un navigateur **ayant accepté les cookies** (au moment où il accepte, ou à sa première requête si son choix est déjà mémorisé) — bots évités par le User-Agent. Objet : « Nouvelle visite depuis Abidjan » (ville, pays, source). Aucune alerte sans accord | 1 alerte par IP et par jour UTC, via une empreinte HMAC (`VISITOR_ALERT_HASH_SECRET`) — l'IP brute n'est ni stockée ni envoyée |
| `CHAT_INTENT` | Le chatbot démarre un questionnaire de devis (`start_questionnaire`) | 1 alerte par conversation |

Les e-mails déjà existants (lead capturé, étapes du devis) ne changent pas et ne sont pas doublés.

**Fiabilité (outbox)** : chaque alerte est d'abord écrite dans la table `NotificationOutbox` (clé unique + `Idempotency-Key` Resend), puis envoyée. Si Resend échoue, la ligne repasse en `PENDING` avec un délai croissant (1 min, 5 min, 15 min, 1 h), jusqu'à 5 tentatives. Un Vercel Cron appelle `/api/notifications/dispatch` une fois par jour à 8 h UTC (protégé par `CRON_SECRET`) pour reprendre les alertes en attente et libérer les envois interrompus : sur le plan Hobby, une reprise a donc lieu au mieux au prochain passage quotidien (entre 8h00 et 8h59). Les lignes envoyées/échouées sont purgées après 30 jours.

**Garde-fou quota** : `DAILY_LIMITS` plafonne le nombre d'alertes créées par jour UTC (40 visites, 25 intentions de devis) pour qu'un pic de trafic n'épuise jamais le quota Resend au détriment des e-mails de leads. Au-delà, l'événement reste visible dans le dashboard ; seul l'e-mail est ignoré.

**Point important sur le consentement :** la bannière cookies (`components/ui/CookieConsent.js`) et la page dédiée **`/cookies`** (lien « Gérer mes cookies » à placer dans le pied de page, voir `t('manageCookies')`) enregistrent un choix ("Tout accepter" / "Refuser l'optionnel"). Le choix pilote : l'enregistrement de l'IP, de la ville, de la région et de la position approximative de la ville ; la carte des visiteurs du dashboard ; l'alerte « Nouvelle visite depuis <ville> ». Un refus explicite **efface** IP, ville, région et position déjà enregistrées pour ce navigateur (toutes ses sessions). En revanche, la mesure d'audience anonyme posée par `middleware.js` (cookies `akatech_visitor` et `akatech_session`) démarre dès la première requête, avant tout choix — ce point n'a pas changé : la page `/cookies` le décrit tel quel.

**Provenance balisée (UTM)** : un lien partagé sur WhatsApp n'envoie aucun referrer. `VisitorTracker` lit `?utm_source=`, `utm_medium` et `utm_campaign` à l'arrivée (valeurs normalisées : minuscules, `a-z 0-9 _ . -`), `/api/track` les revérifie et les range sur la session (`VisitSession.utmSource/utmMedium/utmCampaign`, première balise conservée). `classifySource` (`lib/geo.js`) donne la priorité à `utm_source` : la visite apparaît sous « WhatsApp » dans la carte Provenance au lieu de « Direct ». L'onglet Analytics contient un générateur de liens (« Lien de partage balisé »).

**Carte des visiteurs** : `components/dashboard/VisitorsMapCard.js` (Leaflet + tuiles OpenStreetMap, dépendance `leaflet@1.9.4`) dessine une pastille par ville à partir de `getGeoStats().cityPoints`. Les coordonnées viennent des en-têtes Vercel `x-vercel-ip-latitude/longitude` (arrondies à 2 décimales, enregistrées seulement avec le consentement) ; à défaut, `lib/city-coords.js` retrouve la position des villes connues.

Aucune purge automatique des événements (`PageView`, `VisitorAction`) n'existe dans le code actuel — à prévoir si le volume ou la durée de rétention le justifie.

---

## 🗄️ Base de données

PostgreSQL (testé avec [Neon](https://neon.tech), palier gratuit), schéma dans `prisma/schema.prisma` :

| Modèle | Rôle |
|---|---|
| `Conversation` | Une session de chat — statut ACTIVE / ENDED / CONVERTED |
| `Message` | Chaque tour de la conversation, avec le fournisseur IA utilisé |
| `Lead` | Prospect capturé par l'assistant — score, statut, notes, date de relance (`followUpAt`) |
| `Visitor` / `VisitSession` / `PageView` / `VisitorAction` | Analytics visiteurs (pages vues + clics d'action) pour le dashboard — voir section dédiée plus haut |
| `NotificationOutbox` | File d'alertes e-mail (visites, intentions de devis) : clé unique, statut PENDING → PROCESSING → SENT/FAILED, tentatives et reprises par Cron |
| `Questionnaire` | Réponses au formulaire de devis (`/devis/[type]`) — lien public par token, statut STARTED → SUBMITTED → QUOTED → accepted/declined |
| `Quote` | Devis généré pour un `Questionnaire` : formule tarifaire, fourchette de prix, justification et argumentaire générés par LLM |
| `BlogPost` | Articles du blog (titre, contenu, catégorie, image, publication) |
| `Invoice` | Factures émises par AKATech — créées, modifiées et téléchargées (PNG/PDF) depuis l'onglet **Factures** du dashboard |

> ⚠️ La connexion à la base est **facultative** : sans `DATABASE_URL`, le chat continue de fonctionner normalement (juste sans historique ni dashboard) plutôt que de planter.

> **Note Prisma** : la CLI (`prisma db push`, `prisma generate`) lit `.env`, **pas** `.env.local` — contrairement à Next.js qui lit les deux. Il faut un `.env` classique à la racine avec au moins `DATABASE_URL` pour que les commandes Prisma fonctionnent en local (`.env.local` reste le fichier principal pour tout le reste).

> **Séparation dev / prod** : comme la CLI Prisma ne lit que `.env`, ce fichier doit toujours pointer vers une branche Neon **de développement** (Neon Console → Branches → Create branch), jamais la prod — sinon un `db push` local risque de modifier le schéma en prod par erreur. La branche prod ne vit que sur Vercel (Environment Variables, scope "Production"), jamais dans un fichier local. Le terminal affiche l'hôte connecté au démarrage (`[DB] Connecté à : ...`) pour vérifier en un coup d'œil qu'on est bien sur la branche dev.

> **Prisma 6.x, pas 7.x** — la version 7 a changé la façon de déclarer `datasource.url` dans le schéma (système d'adaptateurs). `package.json` est volontairement figé sur `^6.19.3`.

> **Après avoir tiré cette mise à jour** : les modèles `VisitorAction` et `NotificationOutbox` sont nouveaux, `Lead` gagne la colonne `followUpAt` (date de relance, facultative), et `Visitor.visitCount` passe de `@default(1)` à `@default(0)` (la première session créée l'incrémente) — lance `npx prisma db push` sur ta branche dev avant de relancer le site, puis **sur la base de production avant (ou pendant) le déploiement**, sinon le tracking et les alertes échouent silencieusement côté serveur (le site reste fonctionnel). Les visiteurs existants ne sont pas modifiés.

---

## 💼 Services proposés

> **Toutes ces prestations sont réalisées et livrées directement par AKATech.**

### 01 · Conception de Site Web
Création de sites web modernes, responsive et optimisés pour convertir vos visiteurs en clients. Du portfolio à la plateforme e-commerce, chaque page est conçue avec soin.
**À partir de 200 000 FCFA · 10 à 15 jours**

### 02 · Cartes Interactives & Dashboards
Intégration de cartes interactives Mapbox / Leaflet et de dashboards de visualisation de données. Vos données brutes deviennent des interfaces lisibles et actionnables.
**Sur devis · 7 à 14 jours**

### 03 · Optimisation SEO
Audit technique, recherche de mots-clés, optimisation des pages et de la vitesse pour améliorer votre positionnement sur Google. Vous gagnez en visibilité, AKATech s'occupe du reste.
**Sur devis**

### 04 · Fiche Google My Business
Création ou optimisation de votre fiche Google (NAP, catégories, photos, description SEO local) et suivi mensuel : réponse aux avis, publications et statistiques.
**À partir de 59 000 FCFA · 2 à 7 jours**

### 05 · Intégration IA Chatbot
Un assistant métier conversationnel — ce que nous appelons « chatbot » — intégré à votre site ou à votre application. Il connaît votre activité, répond à vos visiteurs et à vos clients, qualifie les demandes et peut préparer des actions (recherche, suivi, brouillon) que la personne confirme toujours. Même famille d'assistant que celui d'akatech.vercel.app, pensé pour augmenter la productivité de votre business.
**Sur devis · 7 à 14 jours**

### 06 · Intégration de Paiement en Ligne
Intégration de solutions de paiement directement sur votre site — Mobile Money (Orange Money, MTN MoMo, Wave) et carte bancaire selon vos besoins — pour encaisser sans friction.
**Sur devis · 5 à 10 jours**

---

## 🧩 Types de solutions conçues

Familles de projets présentées sur `/services` et l'accueil — une même famille peut couvrir plusieurs paliers de prix (voir Tarifs ci-dessous), et une famille peut ne pas encore avoir de palier dédié.

| # | Solution | Pour qui / pour quoi | Exemples livrés |
|---|---|---|---|
| 01 | 🌐 Sites vitrines & sites métier | Présenter une activité et convertir les visiteurs en clients : entreprise, agence, cabinet, école, pressing, salon, restaurant, portfolio professionnel | MD Laverie Pressing, Chez Florence |
| 02 | 🛒 E-commerce | Vendre des produits en ligne : catalogue, panier, paiement Mobile Money, livraison, gestion des stocks, tableau de bord vendeur | ShopCI, ElvisMarket |
| 03 | 📅 Réservation & rendez-vous | Réserver sans appeler : résidences, hôtels, salons, restaurants, prestations, location de véhicules, salles | New Horizon Service |
| 04 | 🏢 Plateformes & marketplaces | Vraie plateforme multi-utilisateurs : comptes clients/vendeurs, géolocalisation, KYC, paiements répartis, dashboards | Nexura |
| 05 | 🧾 Gestion commerciale & facturation | Digitaliser la gestion quotidienne : devis, factures avec TVA et numérotation automatique, clients, historique des ventes, export PDF | — |
| 06 | ⚙️ Applications web & outils métier | Automatiser un processus propre à l'entreprise : dashboard métier, CRM, gestion de stocks, suivi logistique, portail client, SaaS sur-mesure | MonCashJour, LivreurTrack Pro |
| 07 | 🧮 POS & caisse | Système d'encaissement et de caisse physique | *à venir* |

> Source unique : `WHAT_WE_BUILD` dans `lib/data.js`.

### 🗂️ Classement des réalisations

Chaque projet de `PROJECTS` reçoit une **rubrique** parmi les 7 ci-dessus (`project.category`) et un **slug** d'URL (`project.slug`, tiré du titre : « Jean Edy · Portfolio » → `jean-edy-portfolio`). Les cartes et la page de détail affichent la rubrique (« E-commerce », « Site vitrine »…) à la place de l'ancien champ `type`, qui reste inchangé pour le dashboard, l'Explorer et l'assistant.

| Rubrique | Réalisations |
|---|---|
| Site vitrine | TechFlow, Tati, MK Studio, AKATech, Université les Anges, Jean Edy · Portfolio, MD Laverie Pressing, Redianice |
| E-commerce | ShopCI, ManoBeat 777, Chez Florence, Meëra Kinks |
| Plateforme | TerraSafe, Nexura, KokoEat, Anyama Proxy, Vazi Express |
| Application web | ChapChap Bara, Karnet, REKOLLECTE |
| Réservation | New Horizon Service |
| POS & caisse | ProTech POS |
| Gestion & facturation | — |

- **Reclasser un projet** : modifier son entrée dans `PROJECT_CATEGORY_BY_ID` (`lib/project-categories.js`).
- **Ajouter un projet** : l'ajouter dans `PROJECTS` (`lib/data.js`), puis son id dans `PROJECT_CATEGORY_BY_ID` et ses textes dans `PROJECT_STORIES` (`lib/project-stories.js`). Sa page `/projects/<slug>` et son entrée du sitemap sont créées automatiquement.

---

## 🤝 Processus de travail

6 étapes, alignées sur le contrat de prestation AKATech Studio (source unique : `PROCESS_STEPS` dans `lib/data.js`) :

### 01 · Brief & découverte
Nous échangeons sur votre projet, vos objectifs et vos besoins. Premier échange gratuit et sans engagement.

### 02 · Devis & contrat
Nous définissons le périmètre, le prix et le délai, puis validons le projet ensemble.

### 03 · Acompte & contenus
Vous versez l'acompte (50 %, ou 40 % pour un projet supérieur à 2 000 000 FCFA) et transmettez les éléments nécessaires (logo, informations, visuels...). Le délai démarre lorsque l'acompte et les contenus sont reçus.

### 04 · Conception & développement
Nous concevons et développons votre projet conformément au devis.

### 05 · Prévisualisation & validation
Vous recevez un lien de prévisualisation, testez le projet, et nous effectuons les corrections mineures incluses.

### 06 · Livraison & suivi
Après recette et paiement du solde, le projet est mis en ligne et les accès sont transmis. La période de garantie/support commence ensuite.

---

## 💰 Tarifs AKATech

> Prix en FCFA · Marché ivoirien · Devis gratuit sous 24h · Domaine offert la 1ère année sur toutes les formules · hébergement offert la 1ère année sur Site Vitrine et E-commerce (App Web / SaaS : infrastructure à la charge du client)
>
> **Grille révisée en octobre 2026** (prix relevés, délais en plages plus larges). Source unique : `PRICING` dans `lib/data.js` — les pages `/pricing`, l'assistant IA et le moteur de devis (`lib/quote-calc.js`) la lisent directement.
>
> Le **portfolio** n'a plus sa propre grille : c'est une déclinaison du Site Vitrine (questionnaire dédié sur `/devis/portfolio`, mais devis piochant dans la même grille de prix).

### 🖥️ Site Vitrine (portfolio inclus)
| Formule | Prix | Délai |
|---|---|---|
| LANDING | 200 000 FCFA | 10 à 15 jours |
| **STARTER** ⭐ | 350 000 FCFA | 2 à 3 semaines |
| PREMIUM | 750 000 FCFA | 3 à 5 semaines |

### 🛒 E-commerce
| Formule | Prix | Délai |
|---|---|---|
| STARTER | 650 000 FCFA | 3 à 5 semaines |
| **PRO** ⭐ | 1 100 000 FCFA | 4 à 7 semaines |
| ELITE | 2 000 000 FCFA | 6 à 10 semaines |

### ⚙️ App Web / SaaS
| Formule | Prix | Délai |
|---|---|---|
| MVP / Outil métier | 1 000 000 – 1 800 000 FCFA | 4 à 7 semaines |
| **Plateforme + abonnement** ⭐ | 2 000 000 – 3 800 000 FCFA | 8 à 12 semaines |
| Marketplace multi-acteurs | 4 000 000 – 7 000 000 FCFA | 12 à 20 semaines |
| **Projet complexe** | 7 000 000 – 12 000 000 FCFA | 16 à 28 semaines |

> Le moteur de devis stocke un minimum **et** un maximum (base, PDF, dashboard) : le marketplace et le projet complexe gardent donc une fourchette bornée (au-delà de 12 000 000 FCFA : étude personnalisée). Pour afficher « dès X FCFA, sur devis », il faudrait d'abord adapter ce moteur.

### 📍 Fiche Google My Business
| Formule | Prix | Délai |
|---|---|---|
| **CRÉATION** ⭐ | 59 000 FCFA | 2 à 7 jours |
| OPTIMISATION | 29 000 FCFA | 1 à 3 jours |
| SUIVI MENSUEL | 9 000 FCFA/mois | Continu |

### 🛠️ Maintenance & évolutions
Règle : **15 à 20 % du prix du projet par an**, payée en mensualités (minimum 10 000 FCFA/mois). Le prix va de la formule *Essentielle* à la formule *Avancée*. L'hébergement et les services tiers sont facturés à part par leurs fournisseurs.

| Projet | Maintenance (Essentielle – Avancée) |
|---|---|
| Site Vitrine | 10 000 – 15 000 FCFA/mois |
| E-commerce | 15 000 – 35 000 FCFA/mois |
| MVP / Outil métier | 15 000 – 30 000 FCFA/mois |
| Plateforme + abonnement | 40 000 – 60 000 FCFA/mois |
| Marketplace multi-acteurs | 75 000 – 115 000 FCFA/mois |
| Projet complexe | Sur devis |

> **Paiement** : projet ≤ 2 000 000 FCFA → 50 % à la commande, 50 % à la livraison ; projet > 2 000 000 FCFA → 40 % à la commande, 30 % à la validation de la pré-version, 30 % à la livraison (après recette).
>
> ⭐ = Formule recommandée. Détail complet des fonctionnalités par formule → page [`/pricing`](https://akatech.vercel.app/pricing).
>
> **Délais** : le compte à rebours démarre à la réception de l'acompte (50 %, ou 40 % au-delà de 2 000 000 FCFA) **et** des contenus (textes, logo, photos). Les plages sont volontairement larges : on annonce la fourchette haute et on livre plus tôt si possible. Pour la fiche Google, la validation par Google ne dépend pas d'AKATech.
>
> **Garantie de délai** : en cas de retard du fait d'AKATech, une pénalité s'applique et le client peut demander l'annulation avec remboursement partiel (même formulation sur `/pricing` et dans la FAQ de `lib/data.js`).

---

## 🚀 Installation & démarrage

### Prérequis
- **Node.js** ≥ 18.x
- **npm** ≥ 9.x
- Un compte [Neon](https://neon.tech) (gratuit) si tu veux le dashboard/historique — facultatif
- Une clé [Gemini](https://aistudio.google.com/app/apikey) et/ou [Groq](https://console.groq.com/keys) (gratuites) pour l'assistant IA

### Installation locale

```bash
git clone https://github.com/wthomasss06-stack/akatech-agencenext.git
cd akatech-agencenext
npm install
# → lance automatiquement `prisma generate` (postinstall)
```

Crée **deux fichiers** d'environnement (oui, deux — voir note Prisma plus haut) :

```bash
# .env.local — lu par Next.js (le site)
RESEND_API_KEY=re_xxxxxxxx
FROM_EMAIL=onboarding@resend.dev
ADMIN_EMAIL=ton-email@example.com
GEMINI_API_KEY=xxxxxxxx
GROQ_API_KEY=xxxxxxxx
DATABASE_URL=postgresql://...   # branche Neon "development"
ADMIN_USER=xxxxxxxx
ADMIN_PASSWORD=xxxxxxxx
NEXT_PUBLIC_SITE_URL=http://localhost:3000
CRON_SECRET=un-secret-aleatoire-long   # protège /api/notifications/dispatch
VISITOR_ALERT_HASH_SECRET=un-autre-secret-stable
# (le détail complet et les commentaires figurent dans .env.example)

# .env — lu par la CLI Prisma uniquement
DATABASE_URL=postgresql://...   # même branche "development" que ci-dessus,
                                 # jamais la branche prod (voir note plus haut)
```

Puis, si tu utilises la base de données :
```bash
npx prisma db push   # crée/synchronise les tables dans la branche dev de Neon
```

```bash
npm run dev
# → http://localhost:3000
```

Sans `DATABASE_URL` ni clés IA, le site tourne quand même — juste sans assistant fonctionnel ni dashboard alimenté.

### Build production

```bash
npm run build
npm start
```

| Commande | Description |
|---|---|
| `npm run dev` | Serveur de développement, hot reload |
| `npm run build` | Build de production |
| `npm start` | Sert le build de production |

---

## ☁️ Déploiement

Déployé sur **Vercel**, en rendu **SSR classique** (pas d'export statique) — les routes `/api/contact`, `/api/assistant` etc. sont des fonctions serverless et ont besoin d'un runtime Node, incompatible avec `output: 'export'`.

```bash
npm i -g vercel
vercel --prod
```

Variables d'environnement à configurer sur Vercel (Project Settings → Environment Variables) : `RESEND_API_KEY`, `FROM_EMAIL`, `ADMIN_EMAIL`, `GEMINI_API_KEY`, `GROQ_API_KEY`, `DATABASE_URL`, `ADMIN_USER`, `ADMIN_PASSWORD`, `NEXT_PUBLIC_SITE_URL`, `CRON_SECRET` et `VISITOR_ALERT_HASH_SECRET` (plus `GEMINI_API_KEY_2` à `_4` et les variables Cloudinary si utilisées — voir `.env.example`; `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` est lue au runtime par le navigateur, pas seulement pour l'upload) — pas de fichier `.env` à gérer côté Vercel, tout passe par son interface.

`vercel.json` déclare un Cron quotidien (`/api/notifications/dispatch`, `0 8 * * *`), compatible avec le plan Hobby (une exécution par jour maximum, déclenchée entre 8h00 et 8h59). Sur un plan Pro, tu peux le passer à `*/5 * * * *` pour des reprises plus rapides ; sur Hobby, un planning plus fréquent fait échouer le déploiement. L'envoi immédiat des alertes fonctionne dans tous les cas ; le Cron ne sert qu'aux reprises après échec.

`DATABASE_URL` doit être scopée différemment par environnement (menu déroulant à côté de chaque variable) : branche Neon **prod** pour "Production", branche **dev** pour "Preview" et "Development" — sinon les preview deployments (ou `vercel dev`) touchent la même base que le site en ligne.

`next.config.js` actuel : `trailingSlash: true`, `images.unoptimized: true`.

---

## ⚙️ Fonctionnalités techniques notables

- **Pages de détail des réalisations** (`/projects/[slug]`) — un seul bouton « Détail » par carte (PC, mobile, accueil), page rendue côté serveur, métadonnées + JSON-LD `CreativeWork`/`BreadcrumbList` par projet, 19 URLs dans le sitemap, même fond que l'accueil (`.grid-bg`)
- **Fond commun** — les pages légales (`components/legal/LegalPage.js`) et le dashboard admin (`app/dashboard/page.js`) reprennent le fond de la landing via `components/ui/PageBackground.js` (fond uni + `.grid-bg` + halos verts). La palette du dashboard (`DASH_THEME_*`) utilise les mêmes fonds et cartes que l'accueil
- **Tunnel 3D WebGL** (`/explorer`) — Three.js + GSAP ScrollTrigger, parcourt les 21 projets, textures = vraies captures d'écran
- **Thème clair/sombre** en transition circulaire via **View Transitions API** (repli instantané si non supporté)
- **Bilingue FR/EN** — sélecteur navbar, persisté en `localStorage`, ~200 clés de traduction (`lib/language.js`)
- **Devis en ligne** (`/devis/[type]`) — questionnaire dynamique, classification tarifaire et argumentaire générés par LLM, PDF envoyé par email, décision (accepter/décliner) trackée — voir section Assistant IA
- **Analytics visiteurs interne** — visiteurs uniques/jour (courbe Recharts), clics d'action trackés (WhatsApp, téléphone, chat, formulaire), parcours détaillé par visiteur récurrent — voir section dédiée plus haut
- **Analytics géographique** — pays, ville, IP, système, navigateur et provenance (Facebook, LinkedIn, Google, direct…) de chaque visite, tableau « Visites récentes » dans l'onglet Visiteurs. Localisation tirée des en-têtes Vercel (aucune IP envoyée à un tiers), approximative. **Pays, système et navigateur : tous les visiteurs. IP, région, ville : uniquement ceux qui ont accepté les cookies analytiques**, effacées après 90 jours (`ANALYTICS_IP_RETENTION_DAYS`). Colonnes à créer une fois : `npx prisma db push`.
- **Photo de couverture du blog par glisser-déposer** — `components/dashboard/ImageDropField.js` (réduction en WebP dans le navigateur, 1600 px max) → `POST /api/admin/media` (accès administrateur revérifié, 2 Mo max, type contrôlé sur les octets, dédoublonnage sha256) → table `MediaAsset` en base ; lecture publique et cache d'un an via `GET /api/media/[id]`. Après `npx prisma db push`, brancher le champ dans l'onglet Blog à la place du lien d'image.
- **SEO structuré JSON-LD** (`ProfessionalService`) pensé SEO + AEO + GEO — citable par Google AI Overviews et les LLM
- **`public/llms.txt`** — résumé structuré du site (services, tarifs, pages, contact) au format markdown conventionnel, pour que les LLM (ChatGPT, Perplexity, Claude…) décrivent Studio. avec des informations à jour plutôt que des suppositions
- **Footer "Demander à l'IA"** — liens pré-remplis vers ChatGPT, Claude, Perplexity, Gemini, Grok
- **Formulaire de contact** → Resend, avec limite anti-spam basique en mémoire
- **Marquees de confiance** (`TrustStacksMarquee`, `ConversionMarquee`) sur Accueil / À propos / Services
- **Assistant IA** conversationnel, double fournisseur (Gemini → Groq), capture de leads — voir section dédiée plus haut
- **Factures** (`/dashboard`, onglet Factures) — création, historique et export PNG/PDF (html2canvas + jsPDF, générés à la demande depuis les données de la facture, rien n'est stocké en fichier) ; totaux toujours recalculés côté serveur avant écriture en base

---

## 📞 Contact & devis

| Canal | Info |
|---|---|
| 📱 **WhatsApp** | [+225 01 42 50 77 50](https://wa.me/2250142507750) |
| 📧 **Email** | [wthomasss06@gmail.com](mailto:wthomasss06@gmail.com) |
| 💼 **LinkedIn** | [m-bollo-aka](https://www.linkedin.com/in/m-bollo-aka) |
| 📘 **Facebook** | [AKATech](https://web.facebook.com/profile.php?id=61577494705852) |
| 🌍 **Portfolio perso** | [AKAFOLIO](https://mbolloaka-dev.vercel.app/) |
| 📍 **Localisation** | Abidjan, Côte d'Ivoire 🇨🇮 |

---

## 👨‍💻 Auteur

**M'Bollo Aka Elvis** — Développeur Full-Stack, fondateur AKATech

React · Next.js · Django · Flask · PostgreSQL · GSAP

> _"Des prix honnêtes adaptés au marché africain. Pas de frais cachés, pas de jargon."_

---

<div align="center">

*© 2026 AKATech. Tous droits réservés.*

**[🌐 Visiter le site](https://akatech.vercel.app)** · **[🧭 Mode Explorer](https://akatech.vercel.app/explorer)** · **[📱 WhatsApp](https://wa.me/2250142507750)**

</div>
