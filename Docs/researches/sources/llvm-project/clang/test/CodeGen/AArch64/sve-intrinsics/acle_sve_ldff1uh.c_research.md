# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1uh.c

Source group: `group-005132-a22e4a921f84`
Grouped report: `Docs/researches/groups/group-005132-a22e4a921f84_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1uh.c`
- Purpose: Exercises first-faulting unsigned-halfword loads `svldff1uh*` and widening/gather/index variants.
- Important symbols/config: same `SVE_ACLE_FUNC` overload plumbing; includes scalar, `vnum`, `u32base`/`u64base`, signed/unsigned offset, signed/unsigned index, and scalar base+index helpers.
- Dependencies/integration: lowers through `llvm.aarch64.sve.ldff1.nxv*i16`, `ldff1.gather.scalar.offset`, `ldff1.gather.sxtw`, `ldff1.gather.uxtw`, `ldff1.gather.sxtw.index`, `ldff1.gather.uxtw.index`, and generic 64-bit index gathers.
- Semantics covered: loaded `uint16_t` lanes are always `zext`’d to 32/64-bit results; scalar index-on-base-vector cases multiply by element size with `shl ... , 1`, which is a key ABI/codegen detail for halfword addressing.
- Risks/study notes: strong coverage of address-mode selection, but only IR-level expectations; compare this file with `ldff1ub` and `ldff1uw` to see how element size changes both predicate width and index scaling.
