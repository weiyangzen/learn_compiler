# Research: sources/llvm-project/clang/test/Unit/lit.cfg.py

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Unit/lit.cfg.py`
Purpose: main lit config for Clang unit tests. It sets up the `GoogleTest` format, execution roots, environment propagation (temp dirs and sanitizer vars), shared-library path injection per platform, and disables default Clang configs. Risks/study: `find_shlibpath_var()` references `sys.platform` without importing `sys` locally, so it depends on surrounding lit config state.
