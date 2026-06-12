# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_merge3d.h

## Purpose
`dpu_hw_merge3d.h` declares the DPU merge_3d hardware abstraction, including its operations table, wrapper object, type conversion helper, and constructor.

## Important APIs/Data Structures
`struct dpu_hw_merge_3d_ops` contains `setup_3d_mode`. `struct dpu_hw_merge_3d` embeds a generic hardware block, a register map, an enum index, a catalog pointer, and the ops table. `to_dpu_hw_merge_3d()` converts from `struct dpu_hw_blk` to the concrete wrapper. `dpu_hw_merge_3d_init()` creates wrappers from catalog entries.

## Control Flow
The header defines the call contract: initialize from a catalog entry and use ops after clocks are enabled. There is no local executable flow.

## Dependencies
It includes `dpu_hw_catalog.h`, `dpu_hw_mdss.h`, and `dpu_hw_util.h`, tying merge_3d objects to catalog data, shared DPU enums, and register-map types.

## Integration Points
Resource manager and display topology code can store merge_3d blocks generically through `dpu_hw_blk`, recover them with `to_dpu_hw_merge_3d()`, and call `setup_3d_mode()` when a topology requires 3D blending.

## Risks
Only one operation is exposed, so future merge_3d controls require ABI changes to this ops structure. Callers must null-check initialized blocks if the catalog has no merge_3d resource for a topology.

## Test/Build Signals
Compile signals come from successful inclusion by `dpu_hw_merge3d.c` and topology/resource code. Runtime signals are limited to correct 3D mode programming and no null ops dereferences when merge_3d is absent.
