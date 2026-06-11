# Research: sources/libabigail/relicensing-scripts/replace-spdx-license.sh

Source group: `group-004734-b7c96be65bc4`
Grouped report: `Docs/researches/groups/group-004734-b7c96be65bc4_research.md`

## `sources/libabigail/relicensing-scripts/replace-spdx-license.sh`
- Purpose: in-place SPDX header rewrite helper. It changes a file only if the current extracted SPDX id exactly matches `--from`.
- Important symbols/options: `from_license_id`, `to_license_id`, `input_file`, `main`; accepted flags are `-f|--from` and `-t|--to`. It reads the first 5 lines, extracts `SPDX-License-Identifier`, then runs `sed -i -r "s/$from_license_id/$to_license_id/"`.
- Dependencies/integration: GNU `head`, GNU `sed -r/-i`; intended to be called by `do-relicensing.sh`.
- Risks/study notes: `$input_file` is unquoted in multiple places. The sed replacement is not escaped, so regex metacharacters in license ids are interpreted literally by sed’s regex engine. Replacement is not restricted to the SPDX line, so the first matching text anywhere in the file could be rewritten.
