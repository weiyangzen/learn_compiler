# Research: sources/llvm-project/clang/test/CodeGen/Inputs/sanitizer-extra-source.cpp

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/Inputs/sanitizer-extra-source.cpp`
- Purpose: auxiliary translation-unit input for sanitizer multi-source tests.
- Important symbols/integration: single definition `int extra_global;`. Study note: this exists to influence linkage/source-origin behavior elsewhere, not to test codegen in isolation.
