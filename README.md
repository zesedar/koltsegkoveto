# Költségkövető PWA - Telepítési útmutató

## Mit kell csinálni

Ahhoz, hogy telefonra telepíthető PWA legyen, a fájlokat **HTTPS-en keresztül** kell kiszolgálni. Ez nem működik, ha csak megnyitod a HTML-t a telefonon - kell egy webszerver.

## Legegyszerűbb ingyenes megoldások

### 1. GitHub Pages (ajánlott)

1. Menj a github.com-ra és készíts egy új repository-t (pl. `koltsegkoveto`)
2. Töltsd fel mind az 5 fájlt (index.html, manifest.json, sw.js, icon-192.png, icon-512.png)
3. A repo beállításaiban: **Settings → Pages → Source: Deploy from branch → main → / (root) → Save**
4. Pár perc múlva elérhető lesz: `https://felhasznaloneved.github.io/koltsegkoveto/`

### 2. Netlify (drag & drop)

1. Menj a https://app.netlify.com/drop oldalra
2. Húzd rá a teljes `koltsegkoveto` mappát
3. Azonnal kapsz egy HTTPS linket

### 3. Cloudflare Pages

Hasonló, mint a Netlify, `pages.cloudflare.com`.

## Telepítés a telefonra

### Android (Chrome)
1. Nyisd meg a linket Chrome-ban
2. Egy kis "Telepítés" sáv jelenik meg az app tetején - nyomd meg
   - **VAGY** Chrome menü (⋮) → **App telepítése** / **Hozzáadás a kezdőképernyőhöz**
3. Az ikon megjelenik a kezdőképernyőn, natív alkalmazásként fog indulni

### iPhone (Safari)
1. Nyisd meg a linket **Safari**-ban (nem Chrome-ban!)
2. Nyomd meg a megosztás gombot (négyzet felfelé nyíllal)
3. Görgess le → **Főképernyőhöz adása**
4. Adj neki nevet → Hozzáadás

## Működés

- **Offline is működik** a service worker miatt - internet nélkül is indul
- Az adatok a **telefon böngészőjének localStorage**-jában vannak
- **Figyelem**: ha törlöd a Chrome/Safari adatait vagy eltávolítod az appot, az adatok elvesznek
- Az adatok nem szinkronizálódnak eszközök között

## Fájlok

- `index.html` - a teljes alkalmazás
- `manifest.json` - PWA metaadatok (név, ikonok, színek)
- `sw.js` - service worker az offline működéshez
- `icon-192.png`, `icon-512.png` - app ikonok
