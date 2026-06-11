# Research: sources/libabigail/scripts/svg_to_png_and_pdf.sh

Source group: `group-004734-b7c96be65bc4`
Grouped report: `Docs/researches/groups/group-004734-b7c96be65bc4_research.md`

## `sources/libabigail/scripts/svg_to_png_and_pdf.sh`
- Purpose: batch-export each SVG to both PNG and PDF.
- Important behavior: for each `*.svg`, invokes `inkscape "$i" --export-png="${i//svg/png}" --export-pdf="${i//svg/pdf}"`.
- Dependencies/integration: Bash and Inkscape CLI; a developer utility for asset conversion.
- Risks/study notes: same broad substring replacement issue as the other conversion scripts. Uses legacy `--export-png/--export-pdf` flags, which may not match newer Inkscape CLI conventions.
