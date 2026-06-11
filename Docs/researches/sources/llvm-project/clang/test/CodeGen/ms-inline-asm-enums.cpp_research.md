# Research: sources/llvm-project/clang/test/CodeGen/ms-inline-asm-enums.cpp

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-inline-asm-enums.cpp`
Purpose: verifies enum constant lookup and constant folding inside MS asm expressions. `t1` tests local, namespace, and nested enum lookup; `t2` tests arithmetic/bitwise folding; `t3` tests folded offsets in bracket expressions. Integration role is C++ semantic lookup inside asm parsing; risk is precedence or scope resolution bugs.
