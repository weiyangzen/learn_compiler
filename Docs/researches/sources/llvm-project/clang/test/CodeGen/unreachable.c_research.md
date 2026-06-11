# Research: sources/llvm-project/clang/test/CodeGen/unreachable.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unreachable.c`
Purpose: verifies dead/unreachable statements do not survive into emitted IR. Symbols `f0`-`f3`, external `abort`, and `unreachable` cover dead after-return, dead after-goto, and dead after noreturn call; risk is bogus references to truly unreachable callees.
