# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1sh.c

Source group: `group-005130-8482d5ae89a8`
Grouped report: `Docs/researches/groups/group-005130-8482d5ae89a8_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1sh.c`
- Purpose: Verifies lowering of `svld1sh*` intrinsics, i.e. signed halfword loads widened to 32-bit or 64-bit lanes, across direct, `vnum`, gather-offset, gather-index, and base-vector forms.
- Important configuration: Same test matrix as the other files: C/C++, overloaded/non-overloaded ACLE naming, `+sve` for IR checks, plus assembly-only acceptance under `+sve` and `+sme`.
- Important symbols: `test_svld1sh_{s32,s64,u32,u64}`, `*_vnum_*`, gather-by-base, gather-by-offset, gather-by-index, and gather-by-base-plus-scalar-index/offset. `SVE_ACLE_FUNC` again hides overloaded spelling differences.
- Dependencies and lowering patterns: Checks `llvm.masked.load.nxv*i16`, then `sext` to `i32`/`i64`. Gather lowering uses `...gather.sxtw...`, `...gather.uxtw...`, generic 64-bit gather intrinsics, and index forms like `llvm.aarch64.sve.ld1.gather.*.index.*`. Scalar index forms multiply by element size via `shl i64 ..., 1`.
- Integration role: Exercises a broader ACLE surface than `ld1sb`, especially index-based addressing, making it a representative coverage file for Clang’s selection among related SVE addressing modes.
- Risks: Unsigned result variants still sign-extend because the source element is signed halfword; that semantic is subtle. Index vs offset is easy to confuse: scalar/vector `index` forms are element-scaled, while `offset` forms are byte offsets. Gather checks are entirely skipped when `__ARM_FEATURE_SME` is defined.
- Study notes: This file is useful for learning the distinction between offset and index lowering in SVE. The `shl` by 1 in scalar-index tests shows the element-size scaling that does not appear in raw offset forms.
