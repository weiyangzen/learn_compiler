# Research: sources/linux/drivers/gpu/drm/msm/adreno/adreno_gen7_2_0_snapshot.h

## Purpose
`adreno_gen7_2_0_snapshot.h` defines static snapshot metadata for Gen7.2.0-class Adreno GPUs. It specializes the Gen7 devcoredump register and debugbus capture tables for a larger/different block layout while reusing some Gen7.0.0 descriptors where ranges are unchanged.

## Important APIs/data structures
- Includes `a6xx_gpu_state.h` for snapshot descriptor definitions and also references `gen7_0_0_*` arrays for reused ranges.
- `gen7_2_0_debugbus_blocks[]` expands the debugbus list with additional UCHE/RB/CCU/VFD/USP/TP-style blocks relative to smaller variants.
- `gen7_2_0_shader_blocks[]` defines shader block capture metadata.
- Register arrays cover GPU, GMU, GMUGX, non-context BR/BV, RB/RAC/RBP, GRAS, RB cluster, SP cluster, LPAC-related SP ranges, DBGC, RSCC, CPR, DPM leakage, GPUCC, CX misc, and DPM ranges.
- `gen7_2_0_rb_rac_sel`, `gen7_2_0_rb_rbp_sel`, `gen7_2_0_clusters[]`, `gen7_2_0_sptp_clusters[]`, `gen7_2_0_reg_list[]`, and `gen7_2_0_external_core_regs[]` aggregate the arrays into snapshot sections.

## Control flow
- The file is declarative. Snapshot code walks these arrays to emit devcoredump sections and does not call functions defined here.
- Register arrays are start/end pairs guarded by `static_assert(IS_ALIGNED(sizeof(...), 8))`.
- Cluster and SPTP descriptors combine local Gen7.2.0 arrays with reused Gen7.0.0 arrays to avoid duplicating unchanged register ranges.

## Dependencies
- Depends on generated register/debugbus macros and descriptor types from `a6xx_gpu_state.h`.
- Depends on `adreno_gen7_0_0_snapshot.h` being included in a context where referenced `gen7_0_0_*` arrays are visible, because this file reuses many of them directly.
- Depends on snapshot-reader conventions for register-pair arrays, selector descriptors, and external core register lists.

## Integration points
- Used by the Gen7 snapshot/devcoredump path for GPUs identified as Gen7.2.0-compatible in the Adreno catalog.
- Works with the shared module-level snapshot debugbus toggle while providing the Gen7.2.0-specific block list.
- External core groups integrate non-GPU register banks such as DBGC, RSCC, CPR, DPM leakage, GPUCC, CX misc, and DPM into one crash capture.

## Risks
- Cross-header reuse is convenient but fragile; removing or renaming Gen7.0.0 arrays can break this header or subtly change Gen7.2.0 coverage.
- Pair alignment assertions catch only odd-length arrays, not wrong addresses or wrong block choices.
- Capturing LPAC or expanded block sets on hardware where blocks are fused or inaccessible can cause noisy or incomplete snapshots if the catalog selection is wrong.
- The static data volume makes review error-prone; register-range edits need source-of-truth comparison.

## Test/build signals
- Build validates all referenced local and reused symbols, register macros, and pair-alignment assertions.
- Runtime devcoredump on Gen7.2.0 hardware should show expected GPU/GMU/cluster/external-core sections and complete without register-read stalls.
- Diffing section presence and register counts against known-good snapshots is the primary functional signal.
