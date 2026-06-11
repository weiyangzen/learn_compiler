# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bsl2n.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bsl2n.c`
Purpose: analogous coverage for `svbsl2n`, where the second source is the negated participant in the select operation. Important symbols/configuration: identical harness style to `bsl`/`bsl1n`; tested across signed/unsigned widths and `_n_` scalar endings. Dependencies/integration: validates lowering to `llvm.aarch64.sve.bsl2n.*`, with scalar inputs widened through explicit splat IR. Risks/study notes: the file’s value is in distinguishing the `bsl2n` mapping from closely related `bsl`/`bsl1n`; the repetitive matrix helps catch copy/paste mistakes in builtin tables.
