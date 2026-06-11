# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1uh.c

Source group: `group-005130-8482d5ae89a8`
Grouped report: `Docs/researches/groups/group-005130-8482d5ae89a8_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1uh.c`
- Purpose: Tests `svld1uh*` lowering for unsigned halfword loads widened to 32-bit and 64-bit lanes, including direct loads, `vnum`, gather offsets, gather indices, and base-vector addressing.
- Important configuration: Same harness as adjacent files, including overloaded-form selection and C++ mangling verification.
- Important symbols: `test_svld1uh_{s32,s64,u32,u64}`, `*_vnum_*`, gather-by-base, gather-by-offset, gather-by-index, and base-plus-scalar index/offset wrappers.
- Dependencies and lowering patterns: Direct loads use `llvm.masked.load.nxv*i16` plus `zext`. Gather variants use `...gather.sxtw...`, `...gather.uxtw...`, generic 64-bit gather intrinsics, and scalar index scaling via `shl ..., 1`.
- Integration role: Serves as the unsigned counterpart to `ld1sh.c`, validating the same addressing-mode richness but with zero-extension semantics.
- Risks: Signed result forms (`svint32_t`, `svint64_t`) still use `zext`, which is semantically correct for unsigned-halfword loads but easy to misinterpret. As with other files, gather coverage is absent when SME is enabled.
- Study notes: Best read beside `ld1sh.c`; the control flow and address lowering are nearly identical, and the material difference is the widening op (`zext` vs `sext`).
