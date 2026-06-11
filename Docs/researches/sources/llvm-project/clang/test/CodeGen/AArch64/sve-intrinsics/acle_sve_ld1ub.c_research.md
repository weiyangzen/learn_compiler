# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1ub.c

Source group: `group-005130-8482d5ae89a8`
Grouped report: `Docs/researches/groups/group-005130-8482d5ae89a8_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1ub.c`
- Purpose: CodeGen coverage for `svld1ub*`, i.e. unsigned byte loads widened to 16/32/64-bit lanes, across direct, `vnum`, and gather addressing modes.
- Important configuration: Same `RUN:` matrix as sibling files; `MODE_ATTR` and `SVE_ACLE_FUNC` serve the same SME/overload roles.
- Important symbols: `test_svld1ub_{s16,s32,s64,u16,u32,u64}`, `*_vnum_*`, and gather tests for base vectors, vector signed/unsigned offsets, and base-plus-scalar offsets.
- Dependencies and lowering patterns: Direct loads use `llvm.masked.load.nxv*i8` and then `zext`. Gather lowering mirrors `ld1sb` structurally but swaps the final extension kind; 32-bit offsets use `...gather.sxtw...` or `...gather.uxtw...` depending on offset signedness.
- Integration role: Complements `ld1sb.c` by proving Clang distinguishes signed vs unsigned byte widening while keeping the same addressing-mode surface.
- Risks: Signed destination types (`svint*`) still zero-extend because the source element is unsigned byte; that is correct but non-obvious. There are no index-form gathers in the visible file, unlike some halfword/word cases, so coverage is narrower than a casual scan might suggest.
- Study notes: This is the cleanest place to compare `sext` vs `zext` semantics with otherwise identical byte-load test shapes. `vnum` scaling again comes from lane count in bytes rather than destination element size.
