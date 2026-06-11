# Research: sources/libabigail/scripts/svg_to_plain_svg.sh

Source group: `group-004734-b7c96be65bc4`
Grouped report: `Docs/researches/groups/group-004734-b7c96be65bc4_research.md`

## `sources/libabigail/scripts/svg_to_plain_svg.sh`
- Purpose: batch-convert SVG files to “plain SVG” via Inkscape export.
- Important behavior: loops over `*.svg` and runs `inkscape "$i" --export-plain-svg="${i//svg/plain.svg}"`.
- Dependencies/integration: Bash and Inkscape CLI.
- Risks/study notes: `${i//svg/plain.svg}` rewrites every `svg` substring, not only the extension. CLI flags reflect an older Inkscape interface, so portability depends on installed Inkscape version.
