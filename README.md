# FRAMEVERSE / Visual Culture Archive

FRAMEVERSE is an unofficial fan archive of Zenless Zone Zero artwork, organised into character cards, environments, cinematics, Bangboo designs and interface graphics.

**Website design and development: Xuanze Chen.** This credit concerns the website interface, layout and implementation, not ownership of the featured game imagery.

[Website](https://frameverse.pages.dev/) · [GitHub](https://github.com/xuanz3/Frameverse)

## Preview locally

Node.js 18+ and Python 3 are required for the development and verification commands. The website has no npm dependencies.

```sh
git clone https://github.com/xuanz3/Frameverse.git
cd Frameverse
npm run dev
```

Open http://localhost:4173/. On macOS or Windows, use `start.command` or `start.bat` instead. The committed HTML pages can also be served by any static HTTP server.

## Archive

| Route | Content |
| --- | --- |
| `index.html` | Cinematic hero and featured archive entries |
| `agents.html` | Searchable character cards and 12 individual detail pages |
| `scenes.html` | 24 environment images with category filters |
| `bangboo.html` | 22 entries with class filters |
| `cg.html` | 9 cinematic images |
| `ui.html` | 26 posters and interface graphics |
| `wallpapers.html` | 6 wallpapers |
| `journal.html` | Four editorial articles/entry points |
| `about.html` | Archive context, website credits and rights notice |

Browse by category or open search with Cmd/Ctrl+K. The archive also has an image viewer, character switching, hero controls and reduced-motion support, with layouts for desktop and mobile.

## How the pages are built

- `data/archive.json`: curated inventory and descriptions.
- `build.py`: static HTML and search index generation.
- `assets/site.css`: responsive design system.
- `assets/site.js`: navigation, search, filters and lightbox.
- `media/`: optimized WebP game imagery.
- `scripts/prepare_assets.py`: optional media preparation using Pillow and a local source directory; original source files are not included.
- `tests/`: structural and content validation.

## Development and deployment

```sh
python3 build.py
npm test
```

GitHub Actions verifies that generated pages are current and runs the structural test suite. Optional Playwright scripts provide additional browser checks. Review desktop and mobile layouts when changing the interface.

For Cloudflare Pages, connect the repository, select `main`, use no framework preset and publish the repository root as static output. No server or npm installation is required for the deployed site. Review image redistribution permissions before deployment. Changes can be reviewed through feature branches and pull requests.

## Artwork and credits

FRAMEVERSE is not affiliated with HoYoverse. Zenless Zone Zero, its characters, images and marks remain the property of their respective rights holders. The original art files were provided for the archive; this does not establish a licence for public redistribution or commercial use. Embedded source credits and screenshot identifiers are retained. Confirm permissions before republishing game imagery.

The archive uses character-card artwork rather than standalone Live2D or 3D models. The journal is editorial content, not live game news. There is no live game-data integration, authentication, payment service or 3D model viewer. The website does not enable tracking or personal-data collection.

![FRAMEVERSE homepage preview](docs/home-preview.png)
