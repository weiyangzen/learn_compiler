# Research: sources/llvm-project/clang/test/Sema/bitwise-op-parentheses.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/bitwise-op-parentheses.c`
Purpose: warning/fix-it test for `-Wbitwise-op-parentheses`. Function `bitwise_op_parentheses` enumerates `&`/`^`/`|` precedence mixes and pairs them with `CHECK` fix-it expectations. Integration role: ties parser precedence diagnostics to exact machine-readable edits.
