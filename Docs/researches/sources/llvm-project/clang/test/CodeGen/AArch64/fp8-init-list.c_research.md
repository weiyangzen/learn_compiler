# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-init-list.c

Source group: `group-005104-7b850f459fcf`
Grouped report: `Docs/researches/groups/group-005104-7b850f459fcf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-init-list.c`
- Purpose: verifies FP8 initializer-list handling for vector construction and aggregate initialization/store metadata.
- Important symbols/configuration: `vector_init_test(__mfp8 x)` builds `mfloat8x8_t` from repeated scalar entries; `struct S { __mfp8 x; };` and global `s`; `f(__mfp8 x)` assigns `s = (struct S){x};`.
- Dependencies: `arm_neon.h`, `+neon`, `-O2`; checks both generated vector splat IR and TBAA metadata naming for C vs C++.
- Integration role: covers frontend lowering of FP8 aggregate literals and type-based alias metadata for `__mfp8`.
- Risks/study notes: metadata names (`"__mfp8"`, `"Simple C/C++ TBAA"`) are part of the expected output; good file for studying how scalar FP8 is represented in memory and optimized stores.
