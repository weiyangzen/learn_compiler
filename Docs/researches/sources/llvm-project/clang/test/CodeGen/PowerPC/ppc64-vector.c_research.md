# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-vector.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-vector.c`
Purpose: Tests parameter/return ABI for PPC64 vector types of varying widths, including non-Altivec-sized vectors.

Important symbols/configuration: Typedefs `v2i16` through `v16i16`; `struct v16i16`. Functions `test_v*` and `test_struct_v16i16`.

Dependencies: `vector_size` attribute, sret/byval lowering.

Integration role: Defines when vectors are scalar-coerced (`i32`, `i64`), passed as LLVM vector types, or forced to sret/by-pointer for 32-byte objects.

Risks: Large-vector handling is ABI-sensitive. Plain `v16i16` and `struct v16i16` are treated differently, which is easy to overlook.

Study notes: The struct wrapper of a 32-byte vector is coerced as `[2 x i128]`, while the raw 32-byte vector uses sret plus pointer input.
