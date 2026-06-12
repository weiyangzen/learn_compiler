# Research: sources/linux/drivers/gpu/drm/msm/adreno/adreno_gen7_0_0_snapshot.h

## Purpose
`adreno_gen7_0_0_snapshot.h` defines static snapshot metadata for Gen7.0.0-class Adreno GPUs. The data tells the A6xx/Gen7 devcoredump code which debugbus blocks, shader blocks, register ranges, clusters, SPTP clusters, and external core register groups to capture after a fault.

## Important APIs/data structures
- Includes `a6xx_gpu_state.h`, which defines snapshot descriptor types such as `gen7_shader_block`, `gen7_cluster_registers`, `gen7_sptp_cluster_registers`, `gen7_sel_reg`, and `gen7_reg_list`.
- `gen7_0_0_debugbus_blocks[]` lists debugbus block IDs.
- `gen7_0_0_shader_blocks[]` describes shader-related blocks.
- Register arrays cover pre-crashdumper, post-crashdumper, GPU, GMU, GMUGX, non-context pipe, RB/RAC/RBP, GRAS, PC, RB, SP, TPL1, VFD, VPC, RSCC, CPR, GPUCC, CX misc, and DPM ranges.
- `gen7_0_0_rb_rac_sel` and `gen7_0_0_rb_rbp_sel` describe selector registers needed for indexed RB sub-block capture.
- `gen7_0_0_clusters[]`, `gen7_0_0_sptp_clusters[]`, `gen7_0_0_reg_list[]`, and `gen7_0_0_external_core_regs[]` aggregate the lower-level arrays into the structures consumed by snapshot code.

## Control flow
- This header has no runtime control flow. Snapshot code includes it and iterates the arrays according to descriptor types from `a6xx_gpu_state.h`.
- The register arrays are encoded as start/end pairs, and every such array is protected with `static_assert(IS_ALIGNED(sizeof(...), 8))` so pair alignment is enforced at build time.
- Cluster descriptors optionally include selector descriptors when a capture path must program a selector register before reading a range.

## Dependencies
- Depends on Gen7/A7xx debugbus and register macros from generated Adreno headers made visible through `a6xx_gpu_state.h`.
- Depends on the snapshot engine's interpretation of register-pair arrays and descriptor array termination/counting conventions.
- Some descriptors are reused by later Gen7 snapshot headers, making this file a shared base for closely related GPU revisions.

## Integration points
- Integrated into the Gen7 snapshot/devcoredump path through catalog or state tables that reference the `gen7_0_0_*` arrays.
- Debugbus capture is controlled by the global `snapshot_debugbus` module parameter defined in `adreno_device.c`, but the actual block list lives here.
- External core register arrays allow the snapshot path to include RSCC, CPR, GPUCC, CX misc, and DPM-like register banks outside the main GPU register space.

## Risks
- Register-pair arrays must remain even-sized; missing a start or end value is a build-time assertion failure.
- Wrong register ranges can make devcoredumps misleading, slow, or unsafe if fused-off or inaccessible blocks are touched.
- Shared reuse by other Gen7 headers means edits may unintentionally affect non-7.0.0 revisions.
- This file is large static data, so semantic errors usually compile successfully unless they violate alignment or missing macro checks.

## Test/build signals
- Compilation validates macro availability and all `static_assert()` pair-alignment checks.
- Runtime fault/devcoredump testing should confirm snapshots contain expected Gen7.0.0 sections and do not hang while reading debugbus or external core registers.
- Comparing captured register counts against descriptor array sizes is a useful sanity check after edits.
