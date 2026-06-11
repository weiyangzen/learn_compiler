# Research: sources/llvm-project/clang/test/CodeGen/writable-strings.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/writable-strings.c`
Very small front-end test for `-fwritable-strings`, allowing string literals to initialize `char *` and be mutated. It mostly checks compile-time acceptance/IR emission; the obvious risk is target-independent but semantically dangerous writable-literal behavior.
