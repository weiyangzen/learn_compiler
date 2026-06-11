# Research: sources/llvm-project/clang/test/CodeGen/arm64-abi-vector.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-abi-vector.c`
Purpose: Darwin/Android AArch64 ABI test for odd-sized/ext-vector varargs and fixed args. It defines custom vector types from 2 to 19 chars, 3/5 shorts, 3/5 ints, and 3 doubles, then checks how they are promoted/passed to varargs or fixed functions: small ones are coerced into integer/vector register payloads, 16-byte-aligned mid-sized ones use stack alignment plus `ptrmask`, and large ones decay to by-reference passing.

Dependencies/integration: includes `<stdarg.h>` and compares generic DarwinPCS expectations with Android-specific ones on some small vectors. Study note: this file is rich ABI documentation for non-NEON vector extensions; size/alignment cutoffs, not element type alone, determine whether varargs consume raw payload slots or pointers.
