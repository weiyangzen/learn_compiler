# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_pmov_to_vector.c

Source group: `group-005159-ad1d4447f4a7`
Grouped report: `Docs/researches/groups/group-005159-ad1d4447f4a7_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_pmov_to_vector.c`
- Purpose: tests the reverse direction of `pmov`: predicate-to-vector conversions, both merging (`_m`) and zeroing (`_z`) forms.
- Important symbols/config: `SVE_ACLE_FUNC(A1,A2,A3)` supports overloaded/non-overloaded naming; functions cover signed/unsigned 8/16/32/64-bit vector outputs.
- Dependencies: `arm_sve.h`; `llvm.aarch64.sve.convert.from.svbool.*`; `llvm.aarch64.sve.pmov.to.vector.lane.merging.*` and `...zeroing.*`.
- Integration role: verifies Clang lowers predicate masks into width-specific vector element generation, preserving merge/zero semantics.
- Risks: `_m` coverage starts at 16-bit forms in this file while `_z` includes 8-bit; exact IR shape is sensitive to conversion canonicalization.
- Study notes: merging variants take an existing vector plus converted predicate; zeroing variants are pure predicate-to-vector constructors.
