# Research: sources/linux/drivers/gpu/drm/msm/adreno/adreno_gen7_9_0_snapshot.h

## Purpose
`adreno_gen7_9_0_snapshot.h` defines the largest Gen7 snapshot metadata set in this group. It describes Gen7.9.0 debugbus blocks, GBIF/CX debugbus extras, shader blocks, register ranges, indexed CP registers, clusters, SPTP clusters, and external core register groups for crash/devcoredump capture.

## Important APIs/data structures
- Includes `a6xx_gpu_state.h` for Gen7 snapshot descriptor types and register-list conventions.
- `gen7_9_0_debugbus_blocks[]`, `gen7_9_0_gbif_debugbus_blocks[]`, and `gen7_9_0_cx_debugbus_blocks[]` separate main, GBIF, and CX debugbus capture sources.
- `gen7_9_0_shader_blocks[]` and numerous `gen7_9_0_*_registers[]` arrays describe GPU, GX clock control, GMU, GMUGX, CX misc, DBGC, pipe, RB, SP, TPL1, GRAS, PC, VFD, VPC, CPR, DPM, ACD, GPUCC, ISENSE, and RSCC ranges.
- `gen7_9_0_rb_rac_sel` and `gen7_9_0_rb_rbp_sel` provide RB selector register metadata.
- `gen7_9_0_cp_indexed_reg_list[]` captures CP indexed registers that cannot be represented as plain start/end ranges.
- `gen7_9_0_clusters[]`, `gen7_9_0_sptp_clusters[]`, `gen7_9_0_reg_list[]`, and `gen7_9_0_external_core_regs[]` aggregate the low-level arrays for the snapshot engine.

## Control flow
- This header has no functions or branches. The snapshot engine controls execution by iterating arrays and descriptor lists defined here.
- Plain register arrays are start/end pairs enforced by `static_assert(IS_ALIGNED(sizeof(...), 8))`.
- Indexed CP register descriptors provide a different capture path for register windows selected by index/address/data operations.
- Cluster descriptors organize capture by pipe, cluster, and optional selector so the snapshot output follows hardware topology.

## Dependencies
- Depends on generated Gen7.9.0/A7xx register and debugbus macros, plus `a6xx_gpu_state.h` descriptor definitions.
- Depends on snapshot code support for GBIF/CX debugbus lists and `struct a6xx_indexed_registers`.
- Depends on external-core capture support for CPR, DPM, leakage, ACD, GPUCC, ISENSE, and RSCC arrays.

## Integration points
- Selected by the Adreno Gen7.9.0 catalog path for devcoredump/snapshot collection after hangs or faults.
- Complements A7xx/A8xx fault and hang handling by providing the static map of what state should be collected.
- The global `snapshot_debugbus` parameter controls whether debugbus sections using these block arrays are included.
- Indexed CP register capture integrates with snapshot code that knows how to program CP debug/index windows.

## Risks
- Because this file covers many blocks and external cores, wrong catalog selection or fused-off block handling can make crash capture fail or stall.
- Alignment assertions catch only odd-sized range arrays; incorrect ranges, selector metadata, or indexed-register descriptors can still compile.
- GBIF/CX debugbus arrays introduce more capture domains than earlier headers, increasing dependency on snapshot support code and power-domain availability.
- Large static tables are prone to copy/paste drift across similar BR/BV/LPAC clusters.

## Test/build signals
- Compilation validates register/debugbus macro availability, indexed-register descriptor types, and all pair-alignment assertions.
- Runtime validation should induce or collect a Gen7.9.0 devcoredump and confirm main, GBIF/CX debugbus, CP indexed, cluster, SPTP, and external-core sections complete.
- Section counts and register-range counts should be compared against a known-good Gen7.9.0 snapshot after any table edit.
