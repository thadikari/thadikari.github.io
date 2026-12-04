# thadikari.github.io

Personal page of Tharindu Adikari, built with [Jekyll](https://jekyllrb.com) and deployed to GitHub Pages by GitHub Actions ([.github/workflows/pages.yml](.github/workflows/pages.yml)).

## Run locally

```sh
bundle install
bundle exec jekyll serve      # http://localhost:4000
```

If running on darth, forward the port when connecting: `ssh -i id_rsa -L 4000:localhost:4000 tharindu@128.100.23.27`.

## Editing

| What                         | Where                                      |
| ---------------------------- | ------------------------------------------ |
| About text                   | `index.md`                                 |
| Publications / projects      | `_data/publications.yml` (newest first)    |
| Name, tagline, profile links | `_config.yml`                              |
| Page structure               | `_layouts/default.html`, `_includes/`      |
| Styles (light + dark)        | `assets/css/style.css`                     |
| Slides, posters              | `docs/`                                    |
| Images                       | `assets/img/`                              |

Fonts are self-hosted variable WOFF2 files: [Inter](https://rsms.me/inter/) and [Source Serif 4](https://github.com/adobe-fonts/source-serif), both under the SIL Open Font License (see `assets/fonts/`).
