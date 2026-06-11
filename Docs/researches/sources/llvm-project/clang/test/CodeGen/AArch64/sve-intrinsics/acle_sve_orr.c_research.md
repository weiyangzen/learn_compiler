# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_orr.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_orr.c`
- Purpose: exhaustive CodeGen coverage for SVE `svorr` across signed/unsigned vectors, merge modes `_z`/`_m`/`_x`, scalar-immediate `_n_*` forms, and boolean `svorr_b`.
- Important symbols/config: `MODE_ATTR` adds `__arm_streaming` under SME; `SVE_ACLE_FUNC` switches between full-name and overloaded ACLE spellings; checks distinguish `llvm.aarch64.sve.orr`, `llvm.aarch64.sve.orr.u`, and `llvm.aarch64.sve.orr.z`.
- Dependencies/integration: relies on `<arm_sve.h>`, Clang’s SVE builtin lowering, `opt` cleanup passes, and FileCheck; narrower element widths require `convert.from.svbool.*`; `_z` forms explicitly zero inactive lanes via `select`; scalar forms are splatted with `insertelement` + `shufflevector`.
- Risks/study notes: this file is mostly oracle data for frontend lowering, so drift usually means intrinsic-selection or predicate-lowering regressions; signed and unsigned cases intentionally share many IR shapes, so semantic differences live in ACLE typing and selected intrinsic variant.
