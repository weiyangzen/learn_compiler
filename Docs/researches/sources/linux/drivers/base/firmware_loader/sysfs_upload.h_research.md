# Research: sources/linux/drivers/base/firmware_loader/sysfs_upload.h

## Purpose
`sysfs_upload.h` defines the internal progress model and private state object used by firmware upload support.

## Important APIs/Data Structures
`enum fw_upload_prog` enumerates upload stages: `IDLE`, `RECEIVING`, `PREPARING`, `TRANSFERRING`, and `PROGRAMMING`. `struct fw_upload_priv` stores the registered upload object, owning module, ops table, synchronization lock, work item, active data pointer, remaining byte count, progress stage, and error snapshot.

## Control Flow
The header itself has no executable logic, but it defines the state machine consumed by `sysfs_upload.c`. Progress begins in `IDLE`, moves to `RECEIVING` when payload collection ends, then the worker advances through device-specific preparation, transfer, and programming before returning to `IDLE`.

## Dependencies
It depends on `sysfs.h` for `struct fw_sysfs` integration and on the public firmware-upload types declared in `<linux/firmware.h>`.

## Integration Points
`sysfs_upload.c` is the direct consumer of this header. The fields are surfaced indirectly to user space through `status`, `error`, and `remaining_size` attributes on firmware class devices.

## Risks
This is an internal ABI between the upload worker, sysfs attribute handlers, and registration code. Any field semantic drift would break status reporting or workqueue teardown. Because progress and error are split, callers must update both consistently to preserve meaningful diagnostics.

## Test/Build Signals
Compile-time presence follows `CONFIG_FW_UPLOAD`. Runtime signals are the exact strings and stage transitions emitted by `sysfs_upload.c` based on this enum and struct layout.
