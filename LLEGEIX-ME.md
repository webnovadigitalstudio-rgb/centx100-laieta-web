# Centx100 Laietà · web de proposta

Web d'una pàgina en català (`/`) i castellà (`/es/`), feta el 28/11/2026 per ensenyar-la al negoci. Publicada amb GitHub Pages: https://webnovadigitalstudio-rgb.github.io/centx100-laieta-web/

## Dades del negoci
Restaurant del Club Esportiu Laietà, C/ Pintor Ribalta 2–8, 08028. Tel. 93 448 61 19 i 640 174 553 (WhatsApp), centx100laieta@globalbarcelona.es, IG @centx100laieta. 4,4 a Google.

## D'on surt cada cosa
- Web actual centx100laieta.cat (horaris, contacte, PDF de cartes i fotos de la terrassa)
- Carta de tapes transcrita del PDF Tapes-web.pdf (2022), amb els preus tal com surten al PDF
- Foto de portada: fitxa de Google Maps

No s'ha inventat res: ni preus, ni horaris, ni opinions. El que falta surt a la web com a espai pendent o amb un enllaç per trucar.

## Pendent de confirmar amb el client
- [ ] Confirmar que els preus de la carta de tapes (PDF de 2022) són els vigents
- [ ] Menú del dia: omplir `menu-del-dia.json` (posar "actiu": true). Es pot connectar a un Full de Google perquè l'actualitzin des del mòbil
- [ ] Passar a la web les altres cartes (esmorzars de forquilla, brunch, nit, vermuteria), ara enllaçades als PDF
- [ ] Fotos dels plats
- [ ] Avís legal, privacitat i galetes

## Com editar-la
- El text és a `src/pagina.html`, amb les dues llengües juntes: `[[text en català||texto en castellano]]`.
- Després d'editar: `python build.py` genera `index.html` (català) i `es/index.html` (castellà).
- Commit + push a `main` i GitHub Pages la torna a publicar sola en un minut.
- `assets/base.css` i `assets/base.js` són la base comuna (menú, horari amb «obert ara», galeria, formularis).
- Té `noindex` fins que el client l'aprovi: treure `<meta name="robots" content="noindex">` de `src/pagina.html`.
