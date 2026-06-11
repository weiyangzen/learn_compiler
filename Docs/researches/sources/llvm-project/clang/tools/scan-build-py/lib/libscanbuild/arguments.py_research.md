# Research: sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/arguments.py

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/arguments.py`
Defines all CLI parsing and semantic validation for `intercept-build`, `analyze-build`, and `scan-build`. Important pieces are `create_analyze_parser`, `create_intercept_parser`, `normalize_args_for_analyze`, `validate_args_for_analyze`, and `AppendCommaSeparated`; CTU options are represented with `CtuConfig` instances stored into `args.ctu_phases`. Dependencies are `argparse`, logging reconfiguration, checker discovery from `clang.py`, and CTU capability probing. Its integration role is to normalize command-line UX into the attribute contract expected by `analyze.py` and `intercept.py`. Risks: some normalization/validation branches key off `hasattr(args.ctu_phases, "dir")` even though `ctu_dir` is a separate argument, so correctness depends on `CtuConfig` layout; also parser defaults are reused across modes, so missing attributes are intentionally papered over. Study notes: build-command mode injects a fake `args.cdb = "compile_commands.json"` so report generation can treat both modes uniformly.
