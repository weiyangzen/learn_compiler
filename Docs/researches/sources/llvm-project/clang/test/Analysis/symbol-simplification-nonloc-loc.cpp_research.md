# Research: sources/llvm-project/clang/test/Analysis/symbol-simplification-nonloc-loc.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/symbol-simplification-nonloc-loc.cpp`
Purpose: crash-regression suite for simplifying comparisons that mix `Loc` and `NonLoc` values through pointer-to-integer casts and many operators. Template helpers instantiate multiplicative, additive, and bitwise ops in both operand orders, then add pointer constraints (`if (p)` / `if (p == (int *)0x1b)`) that force simplification. Integration role: covers a historically fragile boundary between pointer reasoning and integer symbolic algebra. Extra tests check simplification before back-casting integers to pointers and null-deref behavior for `0 + p`.
