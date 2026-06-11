# Research: sources/llvm-project/clang/test/Headers/builtins-header.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/builtins-header.c`
- Purpose: Sanity test that `<builtins.h>` is includable in freestanding PowerPC modes and does not break IR generation.
- Notes: The only check is the output triple, so the emphasis is header availability and include path wiring rather than any builtin expansion.
