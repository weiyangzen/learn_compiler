# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/new-array-init.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/new-array-init.cpp`
Purpose: broad lowering test for array-new initialization patterns: variable and constant bounds, brace vs paren syntax, scalar/char/aggregate elements, string literal initialization, unknown bounds, and zero-filling of the remainder. Important symbols are `cir.mul.overflow`/size guards, `_Znam` calls with `allocsize`, direct element stores, `cir.copy` from private constant globals for string literals, and `cir.libc.memset` for trailing zero-init; dependencies are array-new semantics, constant materialization, and LLVM `memcpy/memset`. Integration role: this is the main fast-path conformance suite for array initializer lowering without EH complexity; risk/study note: size adjustment on undersized dynamic bounds and exact string-copy extent are the most correctness-sensitive pieces.
