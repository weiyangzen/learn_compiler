# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bdep.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_bdep.c`
- Purpose: Tests bit deposit intrinsics `svbdep*` under `+sve-bitperm`, including SME streaming acceptance and scalar `_n_` forms.
- Important symbols/config: Run lines include positive SME case with `+ssve-bitperm` and a negative compile-only SME case without it. `STREAMING` is conditional on `__ARM_FEATURE_SME`. FileCheck targets `llvm.aarch64.sve.bdep.x.*`.
- Dependencies/integration/risks/study notes: This file is as much a feature-gating test as a codegen test. The negative `not %clang_cc1 ...` run is important: it proves the intrinsic is rejected in streaming mode unless the subfeature is enabled.
