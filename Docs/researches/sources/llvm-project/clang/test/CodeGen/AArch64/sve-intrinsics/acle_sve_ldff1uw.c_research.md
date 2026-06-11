# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1uw.c

Source group: `group-005132-a22e4a921f84`
Grouped report: `Docs/researches/groups/group-005132-a22e4a921f84_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1uw.c`
- Purpose: Checks first-faulting unsigned-word loads `svldff1uw*` from `uint32_t` with widening to 64-bit lanes and gather/index variants.
- Important symbols/config: same ACLE overload macro and multi-mode `RUN` coverage; function set includes scalar, `vnum`, base-vector gather, offset gather, index gather, and scalar base+index helpers.
- Dependencies/integration: expects `llvm.aarch64.sve.ldff1.nxv2i32`, `ldff1.gather.nxv2i32.p0`, `ldff1.gather.index`, and `ldff1.gather.scalar.offset.nxv2i32.nxv2i64`.
- Semantics covered: widening is always `zext` to 64-bit; `vnum` is implemented as GEP over `<vscale x 2 x i32>`; scalar index-on-base-vector helpers scale index by 4 bytes via `shl`.
- Risks/study notes: narrower than `ldff1ub/uh` because only 64-bit result forms exist here; useful for distinguishing signed-word (`ldff1sw`) from unsigned-word (`ldff1uw`) behavior, since only the extension op changes (`sext` vs `zext`).
