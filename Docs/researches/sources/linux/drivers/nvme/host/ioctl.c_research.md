# Research: sources/linux/drivers/nvme/host/ioctl.c

## Purpose

`ioctl.c` implements userspace passthrough entry points for NVMe block devices, namespace character devices, subsystem multipath heads, and controller character devices. It translates ioctl and io_uring commands into NVMe command structures, maps userspace data and metadata buffers into block requests, enforces privilege/effects checks, submits requests, and returns NVMe results.

## Important APIs/Data Structures

- Flag bits `NVME_IOCTL_VEC` and `NVME_IOCTL_PARTITION` alter buffer mapping and permission checks.
- `nvme_cmd_allowed()` is the central unprivileged passthrough gate. It checks partition use, vendor/fabrics/admin opcodes, command effects, write permission, and `CAP_SYS_ADMIN`.
- `nvme_alloc_user_request()`, `nvme_map_user_request()`, and `nvme_submit_user_cmd()` allocate blk-mq requests, initialize NVMe request-private state, map user data/metadata, execute synchronously, unmap bios, and return results.
- Legacy ioctl paths are implemented by `nvme_submit_io()`, `nvme_user_cmd()`, `nvme_user_cmd64()`, `nvme_ns_ioctl()`, `nvme_ctrl_ioctl()`, `nvme_ioctl()`, `nvme_ns_chr_ioctl()`, and `nvme_dev_ioctl()`.
- io_uring passthrough uses `struct nvme_uring_data`, `struct nvme_uring_cmd_pdu`, `nvme_uring_cmd_io()`, `nvme_uring_cmd_end_io()`, and `nvme_uring_task_cb()`.
- Multipath-head entry points under `CONFIG_NVME_MULTIPATH` are `nvme_ns_head_ioctl`, `nvme_ns_head_chr_ioctl`, and `nvme_ns_head_chr_uring_cmd`.

## Control Flow

- Namespace block ioctl starts at `nvme_ioctl()`, detects partition use, routes controller-level commands to `nvme_ctrl_ioctl()`, and routes namespace commands to `nvme_ns_ioctl()`.
- Namespace character ioctl follows the same routing without partition flags. Controller character ioctl supports admin passthrough, deprecated single-namespace I/O passthrough, controller reset, subsystem reset, and rescan.
- `NVME_IOCTL_SUBMIT_IO` copies `struct nvme_user_io`, accepts only read/write/compare opcodes, calculates data and metadata lengths from namespace geometry, handles protection-information stripping/insertion and extended LBA metadata, builds an NVMe read/write command, and submits it synchronously.
- Admin and I/O passthrough copy 32-bit or 64-bit passthrough structs, validate namespace id consistency, copy command dwords into `struct nvme_command`, check permissions, apply optional timeout, submit to either namespace queue or admin queue, and copy the completion result back to userspace.
- io_uring command submission requires SQE128 and CQE32 support. It reads command fields with `READ_ONCE`, validates flags and namespace id, imports fixed buffers when requested, applies NOWAIT and IOPOLL request flags, maps data/metadata, sets request end_io state, and submits with `blk_execute_rq_nowait`.
- io_uring completion records NVMe status/result, unmaps the saved bio, and either completes inline for local IOPOLL completions or schedules task work so completion occurs in the owning ring context.
- Multipath-head ioctl and io_uring paths acquire the namespace-head SRCU lock, select a live path with `nvme_find_path()`, and delegate to the namespace/controller helper. Controller ioctls intentionally drop the SRCU reference early after taking a controller reference to avoid namespace deletion deadlocks.

## Dependencies

- Shared declarations and helpers in `nvme.h`: controller/namespace structures, `nvme_req_op`, request initialization/cleanup, command effects, passthrough start/end, namespace refs, path lookup, reset/rescan APIs, and exported ioctl prototypes.
- Linux block APIs: blk-mq request allocation, request execution, user buffer mapping, integrity metadata mapping, request polling, and bio unmapping.
- Linux userspace APIs: `copy_from_user`, `put_user`, compat pointer handling, capabilities, file modes, and `force_successful_syscall_return`.
- io_uring command APIs for fixed-buffer import, PDU storage, task-work completion, and poll context matching.
- SED/Opal integration through `is_sed_ioctl()` and `sed_ioctl()`.

## Integration Points

- Block namespace disks use `nvme_ioctl()` through their block-device operations.
- Namespace character devices use `nvme_ns_chr_ioctl`, `nvme_ns_chr_uring_cmd`, and `nvme_ns_chr_uring_cmd_iopoll`.
- Multipath namespace-head disks and character devices use the head variants when `CONFIG_NVME_MULTIPATH` is enabled.
- Controller character devices use `nvme_dev_ioctl()` and `nvme_dev_uring_cmd()`.
- Command-effect tracking integrates with core passthrough sequencing through `nvme_passthru_start()` and `nvme_passthru_end()`.

## Risks

- Permission rules are subtle. Allowing unprivileged passthrough on partitions, vendor/fabrics commands, unsupported-effect commands, or write/effects commands without write-open can escape intended containment.
- Namespace id validation prevents userspace from sending a namespace ioctl to a different NSID. Removing it can redirect commands unexpectedly.
- Metadata mapping depends on block integrity support and namespace PI/extended-LBA layout. Incorrect length/alignment logic can corrupt user buffers or reject valid PI workflows.
- io_uring completion must unmap the saved bio because `req->bio` may be unavailable at completion time; losing that pointer leaks mappings.
- Multipath controller ioctl handling deliberately drops the head SRCU lock before running controller commands. Holding it can deadlock namespace deletion.
- Deprecated controller-char `NVME_IOCTL_IO_CMD` only works with exactly one namespace; multiple namespace controllers correctly reject it.

## Test/Build Signals

- Build signal: exported prototypes in `nvme.h` match this file, including conditional multipath entry points and io_uring command handlers.
- Permission signal: unprivileged identify passthrough succeeds only for the allowed CNS values, while vendor/fabrics/admin-sensitive commands require `CAP_SYS_ADMIN`.
- Buffer signal: data, vectored data, metadata, fixed-buffer io_uring, NOWAIT, and IOPOLL paths map and unmap without leaks or stale completions.
- Multipath signal: namespace-head ioctls route through a selected path and return `-EWOULDBLOCK` or `-EINVAL` when no path is available depending on entry point.
- Administrative signal: reset, subsystem reset, and rescan on controller char devices require `CAP_SYS_ADMIN` and call the corresponding NVMe core helpers.
