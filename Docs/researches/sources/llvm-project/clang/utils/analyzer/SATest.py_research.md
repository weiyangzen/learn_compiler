# Research: sources/llvm-project/clang/utils/analyzer/SATest.py

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/analyzer/SATest.py`
Purpose: CLI front-end for the static analyzer qualification system.

Important symbols/configuration:
- Subcommands: `add`, `build`, `compare`, `update`, `docker`, `benchmark`, and benchmark `compare`.
- `get_projects()` loads `ProjectMap`, optionally filters by explicit project list and `--max-size`, and force-enables explicitly requested projects.
- `compare()` delegates to `CmpRuns.dump_scan_build_results_diff`.
- `docker()` wraps containerized execution via helper functions in the same file.

Dependencies/integration:
- Orchestrates `SATestAdd`, `SATestBuild`, `SATestUpdateDiffs`, `SATestBenchmark`, `CmpRuns`, and `ProjectMap`.
- `entrypoint.py` in the docker image ends up invoking this script.

Risks:
- Subcommand handlers are imported lazily; missing dependencies fail at runtime.
- Docker helpers use `shell=True` with formatted strings and assume specific volume layouts.
- `args.func(parser, args)` assumes a subcommand was provided.

Study notes:
- This is the user-facing entrypoint for analyzer regression workflows; most other analyzer scripts are libraries behind it.
