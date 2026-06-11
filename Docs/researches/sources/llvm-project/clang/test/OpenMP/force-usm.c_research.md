# Research: sources/llvm-project/clang/test/OpenMP/force-usm.c

Source group: `group-005873-fee7c089cb14`
Grouped report: `Docs/researches/groups/group-005873-fee7c089cb14_research.md`

## `sources/llvm-project/clang/test/OpenMP/force-usm.c`
Purpose: device IR regression for `-fopenmp-force-usm` versus default mapping behavior on AMDGPU offload.

Important symbols/configuration: host/device two-stage compile, `REQUIRES: amdgpu-registered-target`, global `GI`, declared-target pointer `pGI`, and a `target map(pGI[:1], GI)` region. `CHECK-USM` expects device code to access `pGI` through `@pGI_decl_tgt_ref_ptr`; `CHECK-DEFAULT` expects direct access via device global `@pGI`.

Dependencies/integration role: tests interaction among Clang offload compilation, host IR import (`-fopenmp-host-ir-file-path`), declare target metadata, and unified shared memory lowering.

Risks/study notes: ABI-sensitive and target-specific. The key behavioral distinction is whether mapped pointer storage is treated as a referenced host pointer under forced USM versus regular mapped device-side storage.
