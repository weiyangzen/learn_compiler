# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_submit.h

## Purpose
`xe_guc_submit.h` declares the external interface for the GuC submission backend. It is the contract used by GT/GuC lifecycle code, GuC CT message dispatch, reset paths, SR-IOV support, and debug/devcoredump code.

## Important APIs/Data Structures
- Lifecycle APIs: `xe_guc_submit_init`, `xe_guc_submit_enable`, and `xe_guc_submit_disable`.
- Recovery/control APIs: reset prepare/wait, stop/start, pause/unpause, VF-specific pause/unpause preparation, and wedge.
- Message handlers: scheduler done, deregister done, exec queue reset, memory CAT error, reset failure, error capture, CGP sync done, and CGP context error.
- Snapshot APIs expose `struct xe_guc_submit_exec_queue_snapshot` capture, delayed capture, print, and free.
- Additional helpers report stopped state, print GuC submission state, register VF exec queues, detect MLRC queues, and rebase context HWS pages.

## Control Flow
- Callers initialize GuC submission before enabling it, then use pause/reset/stop/start transitions around GT reset and power-management events.
- GuC CT dispatchers call the declared handlers when firmware sends completion or error messages.
- Debug and devcoredump callers capture queue snapshots, optionally delay parts of capture, then print and free the result.

## Dependencies
- Depends on forward declarations for `struct xe_guc`, `struct xe_exec_queue`, and `struct drm_printer`.
- Uses `u32` via `<linux/types.h>` and the snapshot type defined in `xe_guc_submit_types.h`.

## Integration Points
- Included by GuC implementation code and any subsystem that needs to coordinate submission lifecycle or handle GuC firmware messages.
- The handler declarations must match the GuC CT action table expected elsewhere in the driver.
- Snapshot functions integrate with debug printing and coredump collection.

## Risks
- This header exposes many asynchronous state transitions; callers must pair pause/unpause and reset prepare/wait/start correctly.
- Handler prototypes use raw `u32 *msg` and `len`, so ABI validation is left to implementation.
- Misusing VF-only helpers on PF/native paths could disturb registration state.

## Test/Build Signals
- Build signals are include compatibility and correct prototypes against `xe_guc_submit.c`.
- Runtime validation comes from GuC submission init/enable, G2H handler dispatch, reset recovery, VF queue registration, and snapshot printing paths.
