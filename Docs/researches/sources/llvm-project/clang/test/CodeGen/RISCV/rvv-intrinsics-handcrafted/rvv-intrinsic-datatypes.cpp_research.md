# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/rvv-intrinsic-datatypes.cpp

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/rvv-intrinsic-datatypes.cpp`
Purpose: exhaustively validates typedefs exposed by `<riscv_vector.h>` by instantiating almost every scalar vector, mask, tuple, BF16, and visible OFP8 type. The FileCheck side verifies their LLVM IR storage layout and alignment.

Important symbols/configuration: feature set is broad: `+v`, `+zvfh`, `+zvfbfmin`, and `+experimental-zvfofp8min`. Key type families include `vbool*`, integer/unsigned/FP LMUL variants, tuple types like `vint8mf8x2_t`, BF16 types like `vbfloat16m1_t`, and FP8 types `vfloat8e4m3*` / `vfloat8e5m2*`.

Dependencies/integration role: this is a header ABI/layout contract test. It ensures the frontend typedef layer maps to specific scalable vector IR types and `target("riscv.vector.tuple", ..., N)` tuples with expected alignment, which is critical for interop and backend correctness.

Risks/study notes: the file is valuable as a lookup table for RVV type lowering, but it is also brittle because any typedef renaming, tuple representation change, or feature-guard adjustment will cause widespread diffs. One notable study point is that tuple IR storage uses opaque target tuple types rather than structs.
