# Research: sources/llvm-project/clang/test/Driver/emit-reproducer.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/emit-reproducer.c`
Purpose: checks crash/error reproducer emission policy under `-gen-reproducer=*` and `-fno-crash-diagnostics`, for fatal crashes, ordinary errors, and success. Dependencies include response files and `%crash_opt`. Role: diagnostic artifact policy contract. Risk: mode semantics and emitted notes are user-visible tooling behavior.
