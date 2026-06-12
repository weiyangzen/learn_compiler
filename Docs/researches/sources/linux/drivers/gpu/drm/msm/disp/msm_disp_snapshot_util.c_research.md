# Research: sources/linux/drivers/gpu/drm/msm/disp/msm_disp_snapshot_util.c

## Purpose
`msm_disp_snapshot_util.c` implements the mechanics of display snapshot capture, printing, and cleanup. It copies MMIO register ranges into memory, duplicates DRM atomic state under modeset locks, invokes DP/DSI/KMS snapshot providers, and formats the result for DRM printers/devcoredump.

## Important APIs/Data Structures
Public functions are `msm_disp_state_print()`, `msm_disp_snapshot_capture_state()`, `msm_disp_state_free()`, and `msm_disp_snapshot_add_block()`. Local helpers include `msm_disp_state_dump_regs()`, `msm_disp_state_print_regs()`, and `msm_disp_capture_atomic_state()`. It uses `struct msm_disp_state` and `struct msm_disp_state_block`.

## Control Flow
Adding a block allocates a block object, formats its name, aligns length, copies registers in 16-byte rows, and appends it to the snapshot block list. Capture iterates KMS DP and DSI arrays, calling each non-null display's snapshot function, then calls the KMS snapshot callback if present, and finally duplicates atomic state under modeset locks with backoff handling. Print emits metadata, each register block, and the duplicated DRM state. Free drops the atomic state, frees each register dump and block, then frees the snapshot.

## Dependencies
The file depends on generated `UTS_RELEASE`, DRM atomic duplication and printing, DRM modeset locking, Linux relaxed MMIO reads, kvzalloc/kvfree, list handling, timestamps, and MSM DP/DSI/KMS snapshot callbacks reachable through `struct msm_kms`.

## Integration Points
It is called by `msm_disp_snapshot.c` for devcoredump capture. Display submodules integrate by exposing `msm_dp_snapshot()`, `msm_dsi_snapshot()`, or `kms->funcs->snapshot()` callbacks that add blocks with `msm_disp_snapshot_add_block()`.

## Risks
`msm_disp_state_dump_regs()` computes allocation length from aligned length times `REG_DUMP_ALIGN`, while loop bounds use aligned length and row count; changes to units can easily introduce over/under-allocation. MMIO reads assume registers are accessible during capture and may require clocks/power to be on. Atomic state duplication can fail and leave `atomic_state` null, which printing handles by omission.

## Test/Build Signals
Runtime signals include devcoredump output with kernel/module/time headers, correctly aligned register rows, DP/DSI/KMS blocks, and DRM atomic state. Fault injection should verify cleanup on partial allocation failure. Build coverage requires DRM atomic helper and modeset lock APIs.
