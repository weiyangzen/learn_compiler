# Research: sources/linux/drivers/nvme/host/pr.c

## Purpose

`pr.c` adapts Linux block persistent-reservation operations to NVMe reservation commands. It converts block reservation types and flags into NVMe reservation register, acquire, release, clear, preempt, and report commands, submits those commands to a namespace or multipath namespace head, and translates NVMe status codes back into block PR results.

## Important APIs/Data Structures

- `nvme_pr_ops` is the exported `struct pr_ops` implementation used by the block layer for NVMe disks.
- `nvme_pr_type_from_blk()` and `block_pr_type_from_nvme()` translate between `enum pr_type` and `enum nvme_pr_type`.
- `nvme_send_ns_head_pr_command()` selects a live path for a multipath `nvme_ns_head` under SRCU and submits the command to that namespace queue.
- `nvme_send_ns_pr_command()` submits the command directly to a concrete `struct nvme_ns`.
- `nvme_status_to_pr_err()` maps NVMe status or path errors to `PR_STS_*`, `-EINVAL`, or `PR_STS_IOERR`.
- Reservation data structures include `struct nvmet_pr_register_data`, `struct nvmet_pr_acquire_data`, `struct nvmet_pr_release_data`, `struct nvme_reservation_status_ext`, `struct nvme_reservation_status`, `struct pr_keys`, and `struct pr_held_reservation`.

## Control Flow

All write-style PR operations build a small NVMe command and associated data payload, set action/type/flag bits in `cdw10`, and call `nvme_send_pr_command()`. Register chooses register or replace based on whether an old key exists and always requests persist-through-power-loss. Reserve, preempt, release, and clear select the appropriate acquire or release action, set the reservation type where needed, and apply `NVME_PR_IGNORE_KEY` only for supported inputs.

`__nvme_send_pr_command()` fills opcode, `cdw10`, and `cdw11`, then dispatches to either the namespace-head multipath path or the direct namespace path. The multipath path returns `-EWOULDBLOCK` when no path is available. The wrapper `nvme_send_pr_command()` preserves negative transport errors and converts non-negative NVMe completion status to block PR status.

Reservation reports use `nvme_pr_resv_report()`. It first requests the extended data structure (`NVME_EXTENDED_DATA_STRUCT`), but if the controller returns `NVME_SC_HOST_ID_INCONSIST`, it retries without extended data and tells callers which layout was used.

`nvme_pr_read_keys()` allocates enough report memory for the requested number of keys assuming extended host IDs, reads the report, copies generation and registration count, and extracts keys from either the extended or legacy layout.

`nvme_pr_read_reservation()` first reads a small report to discover registration count. If registrations exist, it allocates an exact-size report buffer, retries if the registration count changed during the read, sets generation/type, and finds the held reservation key by checking the current-reservation status bit.

## Dependencies

- Block persistent reservation API from `<linux/pr.h>` and block device state from `<linux/blkdev.h>`.
- NVMe host core declarations from `nvme.h`, especially namespace/head structures, multipath helpers, command opcodes, status codes, and `nvme_submit_sync_cmd()`.
- Endianness and unaligned access helpers for NVMe command fields and reservation report layouts.
- Memory allocation helpers `kzalloc`, `kvzalloc`, `kfree`, and `kvfree`.

## Integration Points

- The block layer calls `nvme_pr_ops` through disk persistent-reservation hooks.
- Multipath integration is explicit: PR commands against an ns-head disk use `nvme_find_path()` under `head->srcu` and submit to the selected path's queue.
- Direct namespace integration uses the namespace's request queue and namespace ID from `ns->head`.
- Status integration relies on `nvme_is_path_error()` to report path failures separately from reservation conflicts or generic I/O errors.

## Risks

- PR semantics are sensitive to type and flag translation. Unsupported flags are rejected, but unsupported reservation types silently translate to zero; callers rely on block-layer validation to avoid invalid type use.
- Multipath submission can fail with `-EWOULDBLOCK` when no path is available, so callers must distinguish path unavailability from reservation conflict.
- Reservation reports can race with changing registrations; `nvme_pr_read_reservation()` handles one count mismatch by retrying, but repeated churn can loop until a stable read or allocation failure.
- Extended versus legacy reservation report parsing changes structure layout. Incorrect `eds` handling would read keys from the wrong offsets.
- Buffer sizing uses `struct_size()` and rejects lengths above `U32_MAX`; mistakes here can truncate controller reports or overrun caller-provided key arrays.

## Test/Build Signals

- Build requires NVMe host core and block PR APIs; this file has no module entry point and is compiled as part of the NVMe host stack.
- Functional tests should exercise register, reserve, release, clear, preempt, read keys, and read reservation against a controller supporting NVMe reservations.
- Multipath tests should issue PR operations through namespace-head disks with live, failed, and recovered paths.
- Compatibility tests should cover controllers that support extended reservation reports and controllers that force fallback after `NVME_SC_HOST_ID_INCONSIST`.
- Error tests should verify reservation conflict mapping, invalid opcode/field/namespace mapping to `-EINVAL`, path errors to `PR_STS_PATH_FAILED`, and generic failures to `PR_STS_IOERR`.
