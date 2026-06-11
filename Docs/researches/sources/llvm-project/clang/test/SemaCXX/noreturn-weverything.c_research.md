# Research: sources/llvm-project/clang/test/SemaCXX/noreturn-weverything.c

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/noreturn-weverything.c`
C-mode `-Weverything` regression ensuring ordinary function-pointer locals named `free_func` and uses of `free` do not trigger bogus noreturn diagnostics. It is intentionally simple and exists as a warning-noise guard.
