# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_tblq.c

Source group: `group-005160-6488cb70d57b`
Grouped report: `Docs/researches/groups/group-005160-6488cb70d57b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_tblq.c`
- Purpose: verifies `svtblq` table-lookup intrinsics for SVE2.1/SME2.1 lower directly to `llvm.aarch64.sve.tblq.*`.
- Important symbols/configuration: `SVE_ACLE_FUNC` supports overloaded forms; `ATTR` controls streaming-mode annotations; `RUN` lines cover SVE-only, SME-only, mixed modes, C/C++, and overloaded naming.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.tblq` intrinsics for `i8/i16/i32/i64/f16/f32/f64/bf16`, plus `FileCheck` and `opt`.
- Integration role: regression-tests ACLE typing for q-form table lookup, including signed data with unsigned index vectors and FP/`bf16`/`mf8` variants.
- Risks and study notes: coverage is intentionally shallow but broad; it proves dispatch/type selection, not correctness of lane lookup semantics. Key detail: result type follows `zn`, while the index operand `zm` is always the unsigned integer vector of matching element width; `mf8` lowers through `i8` IR, `bf16` through `bfloat`.
