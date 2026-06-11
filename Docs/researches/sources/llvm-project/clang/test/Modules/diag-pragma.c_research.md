# Research: sources/llvm-project/clang/test/Modules/diag-pragma.c

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/diag-pragma.c`
Purpose: Objective-C test that pragma diagnostic state in imported module code does not leak incorrectly, while user-TU diagnostics still fire on assignment-in-condition. Role: pragma-state deserialization regression. Risk: macro `DIAG_PRAGMA_MACRO` comes from input module.
