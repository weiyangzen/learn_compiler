# Research: sources/llvm-project/clang/test/Format/multiple-inputs-error.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Format/multiple-inputs-error.cpp`
Purpose: verifies `-offset/-length/-lines` are rejected with multiple files. Symbols/config: copied `%t-1.cpp/%t-2.cpp`. Deps/integration: CLI argument validation. Risks/study: single-file-only options must not silently apply to first input.
