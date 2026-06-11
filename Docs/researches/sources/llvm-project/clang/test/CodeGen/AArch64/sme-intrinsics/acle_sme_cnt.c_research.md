# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_cnt.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_cnt.c`
- Purpose: tests ACLE count builtins for SME vector length scaling.
- Important symbols: `svcntsb`, `svcntsh`, `svcntsw`, `svcntsd`; all lower from a single `llvm.aarch64.sme.cntsd()` base with left shifts for smaller element sizes.
- Dependencies/integration: `<arm_sme.h>` and FileCheck on return attributes, including the emitted `range(i64 0, ...)`.
- Risks/study notes: compact but important for canonicalization; study the fact that byte/halfword/word counts are derived from the doubleword count rather than separate backend intrinsics.
