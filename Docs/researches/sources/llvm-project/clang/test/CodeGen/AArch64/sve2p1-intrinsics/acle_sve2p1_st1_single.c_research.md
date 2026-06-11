# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_st1_single.c

Source group: `group-005159-ad1d4447f4a7`
Grouped report: `Docs/researches/groups/group-005159-ad1d4447f4a7_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_st1_single.c`
- Purpose: tests single-vector “quadword” store builtins `svst1wq*` and `svst1dq*`, including `_vnum` variants.
- Important symbols/config: `SVE_ACLE_FUNC` abstracts overloaded names; `svst1wq_*` uses a predicate narrowed to `<vscale x 1 x i1>` and stores one `svuint32_t`/`svint32_t`/`svfloat32_t`; `svst1dq_*` does the same for 64-bit lanes. `vnum` is hardcoded to `1` for WQ and `-8` for DQ.
- Dependencies: `arm_sve.h`; `llvm.aarch64.sve.convert.from.svbool.nxv1i1`; `llvm.aarch64.sve.st1wq.*` and `st1dq.*`; `llvm.vscale.i64()` for address scaling.
- Integration role: checks the single-register SVE2.1 store builtins that are not tuple-based but still depend on scalable addressing and predicate narrowing.
- Risks: unusual negative `vnum` scaling in `st1dq_vnum_*` is only spot-checked through one constant; no non-constant `vnum` path is shown.
- Study notes: this file shows a distinct addressing model from tuple `st1`: `st1wq_vnum` scales by `vscale << 2`, while `st1dq_vnum` multiplies by `-64` bytes for the chosen constant.
