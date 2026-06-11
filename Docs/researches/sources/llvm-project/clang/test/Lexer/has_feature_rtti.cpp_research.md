# Research: sources/llvm-project/clang/test/Lexer/has_feature_rtti.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_rtti.cpp`
Purpose: checks `__has_feature(cxx_rtti)` for normal mode versus `-fno-rtti` / `-fno-rtti-data`. Important symbols/config: emits `foo()` or `bar()` accordingly. Dependencies/integration: PP-visible RTTI state matches frontend semantic configuration. Risks/study notes: `-fno-rtti-data` is treated equivalently for this query.
