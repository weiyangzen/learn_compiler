# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_whilege.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_whilege.c`
- Purpose/config: Tests scalar-counter predicate generators `svwhilege_*` for signed and unsigned 32-bit and 64-bit counters across `b8/b16/b32/b64` predicate granularities.
- Important symbols/deps: Signed cases lower to `llvm.aarch64.sve.whilege.*`; unsigned cases map to `whilehs.*`. Non-`b8` results require `llvm.aarch64.sve.convert.to.svbool.*` to normalize lane-sized predicates into `svbool_t`.
- Integration/risk/study notes: This file is valuable for confirming that source signedness changes the LLVM intrinsic family. It does not cover 8/16-bit scalar counters or loop usage, only direct intrinsic selection and predicate-width conversion.
