# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-stats.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-stats.cpp`
- Purpose: validates `-fsanitize-stats` instrumentation for several CFI categories.
- Key pieces: stats global, ctor calling `__sanitizer_stat_init`, hierarchy `A/B`, and entry points `vcall`, `nvcall`, `dcast`, `ucast`, `icall`.
- Integration / risks / study notes: checks each CFI mode reports a distinct slot/index through `__sanitizer_stat_report`; the magic constants and table layout are intentionally part of the contract here.
