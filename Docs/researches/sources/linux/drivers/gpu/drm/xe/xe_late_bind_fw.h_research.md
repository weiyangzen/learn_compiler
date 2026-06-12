# Research: sources/linux/drivers/gpu/drm/xe/xe_late_bind_fw.h

## Purpose
`xe_late_bind_fw.h` exposes the late-bind firmware lifecycle API to Xe code while keeping component and firmware parsing details private.

## Important APIs/Data Structures
The header forward-declares `struct xe_late_bind` and declares `xe_late_bind_init()`, `xe_late_bind_fw_load()`, and `xe_late_bind_wait_for_worker_completion()`.

## Control Flow
Device setup calls `xe_late_bind_init()`. Resume or reload paths can call `xe_late_bind_fw_load()`. Component removal, suspend, or teardown paths can call `xe_late_bind_wait_for_worker_completion()` to flush queued upload work.

## Dependencies
The only direct include is `<linux/types.h>`. The function implementations depend on the type layout in `xe_late_bind_fw_types.h`.

## Integration Points
The API integrates Xe device setup and PM flows with MEI late-bind service availability. Callers do not need to know firmware IDs, blob paths, or component operation details.

## Risks
The API exposes no explicit cancellation function; flushing waits for work to finish. Callers must use the `struct xe_late_bind` embedded in `struct xe_device` so container conversions in the implementation remain valid.

## Test/Build Signals
Successful builds should resolve these symbols from `xe_late_bind_fw.c`. Runtime tests should verify that calls are no-ops on devices without `has_late_bind` and functional when MEI late-bind support is present.
