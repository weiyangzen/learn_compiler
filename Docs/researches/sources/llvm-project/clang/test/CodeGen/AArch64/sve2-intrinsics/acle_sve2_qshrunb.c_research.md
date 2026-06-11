# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshrunb.c

Source group: `group-005152-5d4ee5424230`
Grouped report: `Docs/researches/groups/group-005152-5d4ee5424230_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshrunb.c`
Purpose: covers `svqshrunb_n_*`, the signed-input to unsigned-output narrowing saturating right-shift bottom intrinsics without rounding. It checks lowering to `llvm.aarch64.sve.sqshrunb.*`.

Important symbols/configuration: uses the standard ACLE macro pattern and tests both explicit and overloaded spellings in C and C++. The immediate set is again `1` and the maximum narrowing shift for each source width.

Dependencies/integration role: depends on `<arm_sve.h>` and guards the signed-to-unsigned narrowing intrinsic family selection. It is the non-rounded analogue of `qrshrunb`.

Risks/study notes: the visible distinction from `qshrnb` is result signedness, and from `qrshrunb` the absence of rounding. This file is short but important for catching accidental family conflation during builtin table changes.
