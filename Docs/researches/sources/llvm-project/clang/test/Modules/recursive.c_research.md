# Research: sources/llvm-project/clang/test/Modules/recursive.c

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/recursive.c`
Purpose: verifies Clang diagnoses cyclic module dependencies cleanly both when compiling a TU and when directly emitting the module. Important dependency is `recursive1.h` importing `recursive2`, with `FileCheck` requiring the full module-build stack trace. Integration role is cycle detection and diagnostics quality.
