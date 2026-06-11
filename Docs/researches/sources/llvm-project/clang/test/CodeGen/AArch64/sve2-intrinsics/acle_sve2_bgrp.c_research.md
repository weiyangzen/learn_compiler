# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bgrp.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bgrp.c`
Purpose: CodeGen regression test for `svbgrp` SVE2 bit-group intrinsics, including vector-vector and vector-scalar forms, with extra SME streaming coverage. Important symbols/configuration: `SVE_ACLE_FUNC` switches between overloaded and non-overloaded ACLE names; `STREAMING` expands to `__arm_streaming` under `__ARM_FEATURE_SME`; RUN lines require `+sve` and `+sve-bitperm`, and separately verify SME acceptance only when `+ssve-bitperm` is present. Dependencies/integration: depends on `<arm_sve.h>` and checks lowering to `llvm.aarch64.sve.bgrp.x.*`; scalar `_n_` forms must first splat the scalar via `insertelement`/`shufflevector`. Risks/study notes: the main ABI-sensitive points are correct feature gating, identical C/C++ behavior, and preservation of the streaming attribute path; the negative RUN line ensures plain SME without bitperm support rejects the source.
