# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_ct_types.h

## Purpose

This header defines the data structures and state enum for GuC Command Transport. It describes CTB ring metadata, snapshots, CT lifecycle state, debug-dead-channel state, fast-request tracking, and the main `struct xe_guc_ct`.

## Important APIs/Data Structures

- `struct guc_ctb_info` mirrors driver-side CTB ring metadata: size, reserved space, head, tail, available space, and broken flag.
- `struct guc_ctb` stores the CTB BO, descriptor map, command map, and info.
- `struct guc_ctb_snapshot` captures descriptor and local info for diagnostics.
- `struct xe_guc_ct_snapshot` captures enabled state, outstanding G2H count, H2G/G2H snapshots, and optional full CTB bytes.
- `enum xe_guc_ct_state` defines not initialized, disabled, stopped, and enabled states.
- Debug-only `struct xe_dead_ct` stores dead-channel reason bits, reporting state, worker, and GuC log/CT snapshots.
- Debug-only `struct xe_fast_req_fence` stores recent fast request fences/actions and optional stack depot handle.
- `struct xe_guc_ct` is the main CT object: mutex, fast spinlock, H2G/G2H CTBs, outstanding credits, workers, state, fence sequence, xarray lookup, waitqueues, workqueue, message buffers, and debug state.

## Control Flow

No functions are implemented here, but the fields define CT behavior in `xe_guc_ct.c`. The mutex serializes normal send/dequeue paths, `fast_lock` serializes G2H channel credit and fast-path reads, `fence_lookup` matches blocking request responses, workers process G2H and safe-mode polling, and `state` gates all send/receive operations.

## Dependencies

The header includes Linux interrupt, iosys-map, spinlock, stackdepot, waitqueue, and xarray types plus GuC CTB ABI descriptor definitions. It forward-declares `struct xe_bo`.

## Integration Points

`struct xe_guc_ct` is embedded in `struct xe_guc`. GuC top-level code initializes and enables it; CT implementation uses all fields; debug/devcoredump code consumes snapshot types; interrupt paths rely on waitqueues and workers declared here.

## Risks

State and credit fields are shared across normal worker, IRQ fast path, reset, and PM contexts, so locking discipline is essential. `g2h_outstanding` controls runtime PM references and must stay synchronized with credit release. Debug stack tracking is conditional, so code must compile and remain useful with and without debug options. Snapshot CTB copying can allocate significant memory if full CTB capture is requested.

## Test/Build Signals

Build coverage validates conditional debug fields under different DRM_XE debug configs. Runtime validation is visible through CT snapshot printouts, dead CT diagnostics, and stable send/receive behavior under interrupt, reset, and runtime PM stress.
