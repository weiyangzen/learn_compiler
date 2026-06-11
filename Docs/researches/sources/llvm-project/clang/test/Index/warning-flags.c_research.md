# Research: sources/llvm-project/clang/test/Index/warning-flags.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/warning-flags.c`
Purpose: verify warning flags propagate through source load and reparse entry points. `foo` lacks a return in non-void context and `bar` contains a useless `int;`; `RUN` variants cover default warnings, `-Wno-return-type`, and `-w`, and `CHECK` ensures exactly the expected diagnostics remain. Integration role: configuration regression for diagnostic filtering.
