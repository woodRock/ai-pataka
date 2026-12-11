# AI Pātaka Lecture Series

Poster and email templates for the **AI Pātaka Lecture Series**, hosted by the
**Hiringa te Mahara** pod of **Abundant Intelligences**.

![Example poster](docs/example-poster-brand.png)

## Quick start

```bash
pip install -r requirements.txt          # jinja2, pyyaml, pillow, tzdata
# LaTeX (for the PDF): apt install texlive-xetex texlive-latex-extra   |  macOS: MacTeX

python3 scripts/new_talk.py 2026-12-02-surname     # creates talks/2026-12-02-surname/talk.yaml
$EDITOR talks/2026-12-02-surname/talk.yaml          # speaker, title, abstract, date, Zoom
python3 scripts/render.py talks/2026-12-02-surname  # -> talks/2026-12-02-surname/build/
```

Outputs in `build/`:

- `poster.pdf` / `poster.png`: A4 poster (see [The poster](#the-poster))
- `email.txt` / `email.html`: announcement email (see [The email](#the-email))
- `email.json`: subject, bodies and attachments, ready for the Pātaka mail service to turn into a draft
- `event.ics`: calendar invite

No LaTeX locally? Run with `--no-pdf` and compile `build/poster.tex` on Overleaf with the **XeLaTeX** compiler (upload `assets/brand/` too, and `assets/fonts/` for the brand fonts; without them it falls back to TeX Gyre Heros).

## The poster

The design follows the Hiringa te mahara logo package (Abundant Intelligences, Dec 2024):

- The primary full-colour logo on a white header.
- Brand colours only: kōkōwai (red ochre), pukepoto (deep twilight blue) and kōwhai (yellow).
- Red headings in Chakra Petch, the closest free match to the brand's chamfered display face. Body text is in IBM Plex Sans.
- The kōwhai / kōkōwai / pukepoto bar under the series name.
- A pukepoto band with the talk title, the bilingual date (e.g. *Rāapa, 2 Hakihea* / Wednesday, December 2nd) and the time.
- Speaker and moderator photos in square frames with a chamfered corner. Any aspect ratio is fine (photos are square-cropped), and a blank `photo:` shows initials instead.
- A footer strip of the brand icons (whetū, mānuka, māmaku, maunga, …), above the Zoom details and a QR code for the Zoom link.

Long titles and bios shrink to fit. Bios of up to about 900 characters read comfortably.

## The email

The email opens and closes in te reo Māori. It includes:

- the series description, plus the talk's optional `series_context` sentence
- the session description and speaker bio
- the Zoom link and details
- an add-to-calendar link
- a table of start times across the configured time zones

**Poster in the body.** Gmail drops inline images from drafts when they're sent. So when `poster_base_url` is set in `config/series.yaml`, `render.py` copies the poster to `talks/<slug>/poster.png`, and the email links to that hosted copy instead of embedding it. **Commit and push `talks/<slug>/poster.png` before creating the draft.** `render.py` warns if the hosted copy is missing or out of date, and raw.githubusercontent.com can take about 5 minutes to update after a push.

`poster.pdf` and `event.ics` are attached. The draft's recipients are left empty for you to fill in.

The repo is public, so everything committed under `talks/` (photos, Zoom links and passcodes, posters) is public too.

## Customising

- Series text, time zones, default moderator, colours, greeting and closing: `config/series.yaml`
- Email signature: `config/signature.txt`
- Poster design: `templates/poster.tex.j2`
- Email wording: `templates/email.txt.j2` and `templates/email.html.j2` (keep them in sync)
- Brand assets: `assets/brand/`
  - logos: colour for white backgrounds, white for navy
  - `icons/`: the icons from page 17 of the logo package
- Fonts: `assets/fonts/` (IBM Plex Sans and Chakra Petch, SIL Open Font License)

See [`CLAUDE.md`](CLAUDE.md) (also `AGENTS.md`) for the field reference, the `email.json`
contract and the workflow AI agents follow. Claude Code users can also run the
`draft-lecture-announcement` skill.
