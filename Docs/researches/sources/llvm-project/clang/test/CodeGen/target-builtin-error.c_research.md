# Research: sources/llvm-project/clang/test/CodeGen/target-builtin-error.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-builtin-error.c`
Purpose: simplest feature-gating failure: `foo` calls `__builtin_ia32_addsubps` and should diagnose that SSE3 is required. Integration role is baseline builtin feature enforcement. Risk is accidental relaxation of builtin checks.
