# Research: sources/llvm-project/clang/test/Sema/aarch64-fixed-global-register.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-fixed-global-register.c`
Purpose: validates AArch64 global register variable constraints. Important symbols are register-bound globals like `w0`, `x0`, `w4`, `x4`, `w18`, `x18`, and deliberate size mismatches or unsuitable registers like `x15`, `w3`, `x3`. Role: checks size matching, reserved-register allowances, and target-specific `x18` restrictions.
