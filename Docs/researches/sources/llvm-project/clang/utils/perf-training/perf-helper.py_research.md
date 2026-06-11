# Research: sources/llvm-project/clang/utils/perf-training/perf-helper.py

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/perf-training/perf-helper.py`
Shared helper for perf-training workflows: cleaning artifacts, merging profraw/fdata, wrapping `perf`, `dtrace`, and `cc1`, converting perf data to BOLT/CSSPGO formats, generating order files, and driving BOLT optimization. Important areas are the command dispatch table, symbol-order heuristics (`form_by_*`), DTrace parsing, and `bolt_optimize`; it integrates under multiple CMake and lit targets. Risks/study notes are substantial: missing `random` import for `form_by_random`, several heuristics assume specific tool output formats, some subprocess output is iterated as a string rather than lines, and `bolt_optimize`/`perf2bolt` argument assembly looks brittle.
