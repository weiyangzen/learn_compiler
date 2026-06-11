# Research: sources/llvm-project/clang/test/Sema/builtins-x86_64.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-x86_64.c`
Purpose: negative test on an `i386` triple verifying that x86_64-only builtin spellings are unknown rather than merely ill-typed. It declares vector aliases and then calls many `*_64` builtins, each expected to produce “use of unknown builtin”. Integration role: this complements positive feature/range tests by ensuring target builtin registration itself is scoped correctly. Study note: every failure is at name-lookup/registration level, not semantic argument checking.
