# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p2-intrinsics/acle_sve2p2_expand.c

Source group: `group-005161-a656727fd17f`
Grouped report: `Docs/researches/groups/group-005161-a656727fd17f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p2-intrinsics/acle_sve2p2_expand.c`
- Purpose: Companion to `compact`, testing `svexpand_*` lowering across a broader type matrix including 8/16/32/64-bit integer and FP forms.
- Important symbols/config: Same SME-vs-SVE header split and `STREAMING` macro as `compact`; same overloaded-name macro.
- Dependencies: SVE2.2/SME2.2 feature runs, `opt` cleanup passes, and C/C++ FileCheck coverage. Predicate width conversion is emitted for all but 8-bit lanes.
- Integration role: Ensures ACLE `svexpand_*` calls lower to `llvm.aarch64.sve.expand.*` with the correct per-type scalable vector IR and correct `svbool_t` narrowing for 16/32/64-bit element widths.
- Risks: Still only codegen coverage; any semantic mismatch in how expanded elements should be placed would not be detected here.
- Study notes: This file is a good reference for predicate-lane mapping by element size: `nxv8i1` for 16-bit lanes, `nxv4i1` for 32-bit, `nxv2i1` for 64-bit.
