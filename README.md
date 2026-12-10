# pavelteterin.com

Source for the personal academic site, built by GitHub Pages with Jekyll.

## Where things live

- `index.html` — About page (bio, photo, links)
- `cv/index.html` — CV summary, download button and in-page viewer
- `assets/teterin_cv.pdf` — the CV itself; replace this file (same name) to update the CV everywhere
- `research/index.html` — layout of the Research page; the papers themselves are in `_data/papers.yml`
- `seminar-series/index.html` — layout of the Seminar Series page; talks are in `_data/seminars.yml`
- `_layouts/default.html` — shared header, menu, footer and Google Analytics tag
- `assets/css/site.css` — styles

## Common edits

- **New paper or status change:** edit `_data/papers.yml`. `status` is `working` or `published`; entries show in file order.
- **New seminar:** add a talk under the right term in `_data/seminars.yml` (newest term first).
- **New CV:** upload a new `assets/teterin_cv.pdf` and update "Last updated" in `cv/index.html`.
