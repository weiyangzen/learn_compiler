# Research: sources/llvm-project/clang/test/Driver/fplugin.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fplugin.c`
Checks that each `-fplugin=...` becomes a cc1 `-load` argument, preserving multiplicity and order. It is a small but important plugin-loading bridge test between GCC-style driver syntax and Clang frontend invocation.
