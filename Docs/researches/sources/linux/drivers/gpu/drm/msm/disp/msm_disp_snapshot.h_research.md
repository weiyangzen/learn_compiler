# Research: sources/linux/drivers/gpu/drm/msm/disp/msm_disp_snapshot.h

## Purpose
`msm_disp_snapshot.h` declares the MSM display snapshot/devcoredump data model and APIs. It provides the shared structures used to capture register blocks, duplicated atomic state, timestamp, and device identity for display fault diagnostics.

## Important APIs/Data Structures
`struct msm_disp_state` stores device pointers, a list of register blocks, duplicated DRM atomic state, and capture time. `struct msm_disp_state_block` stores a block name, list node, size, copied register state, and base address. Constants include `MSM_DISP_SNAPSHOT_MAX_BLKS`, `MSM_DISP_SNAPSHOT_DUMP_IN_CONSOLE`, and `REG_DUMP_ALIGN`. Public functions cover init/destroy, async and sync capture, state printing, capture utilities, freeing, and adding register blocks.

## Control Flow
The header defines the contract where drivers initialize snapshot infrastructure, trigger async or sync capture, add register blocks during capture, print captured state through a DRM printer, and free the snapshot after devcoredump consumption.

## Dependencies
The header includes DRM atomic/device/print/debugfs types, internal DRM CRTC definitions, Linux list, delay, spinlock, time, uaccess, dma-buf, slab, PM, kthread, devcoredump, and MSM KMS definitions.

## Integration Points
DP, DSI, and KMS-specific snapshot callbacks add blocks through `msm_disp_snapshot_add_block()`. The async snapshot file and utility file share these declarations. The duplicated atomic state integrates with DRM's atomic debug printing.

## Risks
The header includes a broad set of internal and subsystem headers, including an internal DRM path, which can be sensitive to upstream API churn. Register block names are fixed-size, so overly long names are truncated. Consumers must treat captured register data as a snapshot copy, not live MMIO.

## Test/Build Signals
Build signals include compatibility with DRM atomic helper APIs and devcoredump APIs. Runtime signals include readable block names, aligned register dumps, valid timestamps, and correct freeing of atomic state and block allocations.
