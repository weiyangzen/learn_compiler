# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-cast.c

Source group: `group-005104-7b850f459fcf`
Grouped report: `Docs/researches/groups/group-005104-7b850f459fcf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-cast.c`
- Purpose: checks that FP8 Neon vector casts lower to pure bit reinterpretation, not numeric conversion.
- Important symbols/configuration: `mfloat8x8_t`, `mfloat8x16_t`, casts to/from `int8x{8,16}_t`, `float32x{2,4}_t`, and `poly128_t`; both C and C++ name mangling paths are checked.
- Dependencies: `#include <arm_neon.h>`, `-target-feature +neon`, mem2reg pipeline, `REQUIRES: aarch64-registered-target`.
- Integration role: validates front-end type semantics for new FP8 vector types and their ABI-preserving representation as `<N x i8>` in IR.
- Risks/study notes: size-compatible casts return operands unchanged or via `bitcast`; this file is a good reference for representation equivalence boundaries, especially scalar-vector bitcasts involving `i128` and float vectors.
