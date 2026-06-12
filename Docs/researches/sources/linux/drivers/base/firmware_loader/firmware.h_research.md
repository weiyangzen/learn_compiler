# Research: sources/linux/drivers/base/firmware_loader/firmware.h

## Purpose
`firmware.h` is the internal contract for firmware-loader state. It defines option flags, request status tracking, the private request object, and compile-time APIs for built-in firmware and paged-buffer support.

## Important APIs/Data Structures
`enum fw_opt` encodes behaviors such as uevent fallback, async operation, no-warning mode, no-cache mode, sysfs/platform fallback policy, and partial reads. `enum fw_status`, `struct fw_state`, and `struct fw_priv` model request progress and ownership. Inline helpers such as `__fw_state_wait_common()`, `fw_state_start()`, `fw_state_done()`, and `fw_state_aborted()` implement the request state machine. External APIs declared here include `alloc_lookup_fw_priv()`, `assign_fw()`, `free_fw_priv()`, and optional paged-buffer helpers.

## Control Flow
Callers allocate or look up a `fw_priv`, initialize the state, and transition it through `UNKNOWN` -> `LOADING` -> `DONE` or `ABORTED`. Waiting threads block on the embedded completion. When `DONE` or `ABORTED` is set, the helper completes all waiters and, when sysfs fallback is enabled, removes the request from the pending fallback list.

## Dependencies
The header depends on the public firmware API, kref, completion, list primitives, and multiple `CONFIG_*` feature flags that alter the shape of `struct fw_priv` and the available helpers.

## Integration Points
Every firmware-loader source in this directory includes this header. `main.c` owns allocation, caching, and file loading; `sysfs.c` owns the user-written data path; `fallback.c` and `fallback_platform.c` manipulate the same `fw_priv` state; `sysfs_upload.c` relies on paged-buffer support and reset semantics.

## Risks
This is a highly central internal ABI. Any mismatch between the state transitions expected by `main.c`, `sysfs.c`, and fallback code can strand waiters or leak pending-list membership. The conditional fields in `struct fw_priv` also mean out-of-tree users would be extremely fragile.

## Test/Build Signals
Compile-time signals are the presence of optional fields and inline stubs under `CONFIG_FW_LOADER`, `CONFIG_FW_LOADER_PAGED_BUF`, and `CONFIG_FW_LOADER_USER_HELPER`. Runtime correctness is visible through successful wakeups, correct `-ETIMEDOUT`/`-ENOENT` translation, and clean teardown of shared/batched requests.
