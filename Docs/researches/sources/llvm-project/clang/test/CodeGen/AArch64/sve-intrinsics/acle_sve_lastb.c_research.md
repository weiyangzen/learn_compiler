# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_lastb.c

Source group: `group-005129-b4a01260b88d`
Grouped report: `Docs/researches/groups/group-005129-b4a01260b88d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_lastb.c`
- Purpose: Mirrors `lasta` coverage for `svlastb_*`, validating “last before”/“last matching lane” style extraction through the `lastb` intrinsic family.
- Important symbols/config: Same macro/streaming setup as `lasta`; C/C++, overloaded, IR, and assembly acceptance coverage.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.lastb.*`, and `convert.from.svbool.*`.
- Integration role: Ensures each element type lowers to the correct scalar-returning backend intrinsic with proper predicate width conversion.
- Risks: Same bf16 warning-based negative coverage as `lasta`; IR checks are also tightly bound to exact predicate-conversion placement.
- Study notes: Best read side-by-side with `lasta.c`; the files mainly validate frontend selection of one intrinsic family vs another.
