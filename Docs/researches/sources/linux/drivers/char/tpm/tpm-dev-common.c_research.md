# Research: sources/linux/drivers/char/tpm/tpm-dev-common.c
## Purpose
This file implements the shared userspace character-device I/O engine for `/dev/tpm*` and resource-managed TPM file descriptors. It handles synchronous and asynchronous command submission, response buffering, poll support, and the TPM2 space preparation/commit path for virtualized handles.

## Important APIs/Data Structures
- `struct file_priv` from `tpm-dev.h` carries chip pointer, optional `tpm_space`, buffer state, timers, work items, and wait queues.
- `tpm_dev_transmit()` wraps `tpm2_prepare_space()`, `tpm_transmit()`, and `tpm2_commit_space()`.
- `tpm_common_open()`, `tpm_common_read()`, `tpm_common_write()`, `tpm_common_poll()`, and `tpm_common_release()` are shared by both TPM device node types.
- `tpm_dev_async_work()` and `tpm_timeout_work()` implement nonblocking write completion and stale-response cleanup.

## Control Flow
Open initializes per-file state and binds the chip and optional space. Write validates command size and internal state, copies the user buffer into `data_buffer`, and either queues async work for nonblocking files or directly acquires chip ops and transmits synchronously. On TPM2 chips, `tpm_dev_transmit()` may rewrite handles through `tpm2_prepare_space()` and later translate/save context through `tpm2_commit_space()`. Read copies out the buffered response, supports partial reads by decrementing `response_length`, and clears timers/work when the response has been fully consumed. Poll reports readable when a response is pending and writable otherwise.

## Dependencies
- Generic TPM command path in `tpm-interface.c`.
- TPM2 resource management helpers in `tpm2-space.c`.
- Workqueue, timer, usercopy, and poll infrastructure.

## Integration Points
- Used by `tpm-dev.c` and the TPM resource-manager device implementation outside this subset.
- Bridges userspace file operations to the common chip locking model through `tpm_try_get_ops()` / `tpm_put_ops()`.
- The optional `space` parameter is what differentiates plain `/dev/tpmX` from context-virtualized TPM2 use.

## Risks
- State machine correctness matters: writes are rejected while unread responses or queued commands exist, and mistakes here would create command/result interleaving bugs visible to userspace.
- The deprecated 120-second user-read timeout silently discards buffered responses; this protects kernel resources but can surprise slow or misbehaving consumers.
- Asynchronous errors are returned later through read rather than write, which complicates userspace debugging.

## Test/Build Signals
- `tpm_dev_common_init()` allocating `tpm_dev_wq` is a module-init prerequisite for all userspace command traffic.
- Partial-read handling, `poll()`, and nonblocking writes are the main behavioral surfaces that integration tests should exercise.
- Warning `TPM user space timeout is deprecated` is the main runtime signal for abandoned responses.
