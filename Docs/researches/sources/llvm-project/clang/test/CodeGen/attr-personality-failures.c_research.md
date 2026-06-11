# Research: sources/llvm-project/clang/test/CodeGen/attr-personality-failures.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-personality-failures.c`
Purpose: negative tests for `__personality__`, covering mismatched redeclarations, non-function operands, and misuse on variables. Symbols include `__swift_personality_v0/v1/v2`, `__swift_personality_int`, `function`, and `variable`. Integration is semantic validation under `-fexceptions`; risk is mostly diagnostic wording and source-location stability.
