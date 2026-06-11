# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_uzpq1.c

Source group: `group-005160-6488cb70d57b`
Grouped report: `Docs/researches/groups/group-005160-6488cb70d57b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_uzpq1.c`
- Purpose: verifies `svuzpq1` unzip-part-1 intrinsics lower to `llvm.aarch64.sve.uzpq1.*` across integer, FP, `bf16`, and `mf8` types.
- Important symbols/configuration: simplified 2-argument `SVE_ACLE_FUNC` macro reflects the builtin naming pattern here; `ATTR` covers SME streaming annotations; `RUN` lines mirror the SVE2.1/SME2.1, C/C++, and overloaded-form test matrix.
- Dependencies: `<arm_sve.h>`, LLVM `uzpq1` intrinsics for each lane type, `FileCheck`, and `opt`.
- Integration role: regression for q-form permutation builtin availability and type-directed intrinsic selection under both SVE and SME-flavored compilation modes.
- Risks and study notes: these are straight-through wrappers, so they validate dispatch more than permutation semantics. Study this file alongside `tblq`/`tbxq`: all three are q-form data rearrangement/look-up tests, and all show the same direct mapping from ACLE type family to the corresponding scalable LLVM vector element type.
