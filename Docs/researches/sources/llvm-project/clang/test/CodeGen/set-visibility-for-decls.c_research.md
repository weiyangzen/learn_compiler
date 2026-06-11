# Research: sources/llvm-project/clang/test/CodeGen/set-visibility-for-decls.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/set-visibility-for-decls.c`
Purpose: validates `-fapply-global-visibility-to-externs` for external variable and function declarations. Explicit `visibility("hidden"|"protected"|"default")` attributes must win over the global default, while plain `extern int var;` and `int func(void);` inherit the command-line visibility. Integration role is declaration attribute synthesis in CodeGen; risk is accidental application of TU-wide visibility to already-annotated declarations.
