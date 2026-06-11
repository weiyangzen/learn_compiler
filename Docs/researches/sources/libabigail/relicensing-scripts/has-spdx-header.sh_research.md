# Research: sources/libabigail/relicensing-scripts/has-spdx-header.sh

Source group: `group-004734-b7c96be65bc4`
Grouped report: `Docs/researches/groups/group-004734-b7c96be65bc4_research.md`

## `sources/libabigail/relicensing-scripts/has-spdx-header.sh`
- Purpose: detect an SPDX license identifier near the top of a file and emit either the license string or a “no license” result.
- Important symbols/options: `display_usage`, `emit_output_no_license`, `emit_output_with_license`, `main`; flags `-f|--file`, `-q|--quiet`, `--show-no-spdx`. `main` inspects only the first 5 lines via `head --lines=5` and extracts with `sed -E`.
- Dependencies/integration: GNU-style `head` option syntax and `sed -E`; useful as a helper for repository-wide license auditing scripts.
- Risks/study notes: `$file` is unquoted in `head`, so whitespace or glob characters in paths are unsafe. Only the first 5 lines are scanned. `--show-no-spdx` oddly checks for a second argument and reuses it as `display_file_name`, so callers need to match this custom CLI shape exactly.
