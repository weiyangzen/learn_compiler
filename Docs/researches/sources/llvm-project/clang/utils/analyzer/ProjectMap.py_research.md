# Research: sources/llvm-project/clang/utils/analyzer/ProjectMap.py

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/analyzer/ProjectMap.py`
Purpose: loads, validates, manipulates, and saves the analyzer project registry (`projects.json`).

Important symbols/configuration:
- `DownloadType`: `git`, `zip`, `script`.
- `Size`: analysis-time classification enum with `from_str()` for CLI filtering.
- `ProjectInfo`: immutable project descriptor with `with_fields()` helper.
- `ProjectMap`: resolves default map path, loads JSON, validates required fields, and serializes back while omitting default-valued fields.

Dependencies/integration:
- Used by SATest subcommands for project selection, adding projects, and updating references.
- Git projects require extra `origin` and `commit` fields.

Risks:
- `_parse_project()` types are lightly validated; JSON shape errors surface late.
- Error message typo in `_get_git_params()` (`Profect`).
- Saving omits defaults intentionally, so serialized JSON depends on `NamedTuple` defaults.

Study notes:
- `Size.UNSPECIFIED` is intentionally ordered last so `project.size <= max_size` filters it out for bounded selections.
