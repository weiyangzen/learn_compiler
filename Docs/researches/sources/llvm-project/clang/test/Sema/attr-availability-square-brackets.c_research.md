# Research: sources/llvm-project/clang/test/Sema/attr-availability-square-brackets.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-square-brackets.c`
Purpose: tests C++11-style `[[clang::availability(... )]]` syntax in C mode, including bad stage ordering, messages, enum attrs, redeclarations, and unknown platform/stage diagnostics. Important symbols are `f0`, `f1`, `f2`, `ATSFontGetName`, enum constants, `x`, and invalid `i`. Dependencies are square-bracket attribute parsing and availability diagnostics. Integration role: syntax-surface parity test for attribute spellings. Risks/study notes: the final declaration intentionally stacks an unknown platform with an invalid stage name to get both warning and error paths.
