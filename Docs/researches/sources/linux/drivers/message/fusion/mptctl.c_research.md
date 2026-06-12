# Research: sources/linux/drivers/message/fusion/mptctl.c

## Purpose

`mptctl.c` implements the Fusion MPT misc-device ioctl driver exposed as `/dev/mptctl`. It lets privileged user-space tools query adapter and target information, read/enable/report cached events, issue firmware download/replacement operations, request hard resets, and pass selected MPI commands through to the IOC. It also bridges asynchronous firmware events to `SIGIO` users and provides 32-bit compat translations for pointer-bearing ioctls.

## Important APIs and Data Structures

- `mptctl_fops` exposes `.unlocked_ioctl`, `.fasync`, and optional `.compat_ioctl` through a `miscdevice`.
- `mptctl_id` and `mptctl_taskmgmt_id` are base callback contexts for general ioctl replies and task-management replies.
- `mpctl_mutex` serializes top-level ioctl and fasync operations across adapters; each adapter also uses `ioc->ioctl_cmds.mutex`.
- `struct buflist` tracks temporary DMA buffers used to build SGLs for firmware download and command data buffers.
- `mptctl_reply()` copies reply frames and SCSI sense data into `ioc->ioctl_cmds`, completes waiters, and handles continuation replies.
- `mptctl_taskmgmt_reply()` completes `ioc->taskmgmt_cmds` and clears the task-management-in-progress flag.
- `mptctl_do_mpt_command()` is the central MPI passthrough implementation. It validates sizes, copies the user message frame, filters allowed MPI functions, adds data-in/data-out SGLs, submits the command, waits, copies reply/sense/data back, and frees DMA resources.
- `mptctl_do_fw_download()` builds `FWDownload_t` requests with transaction SGE plus simple SGE fragments backed by DMA memory.
- `kbuf_alloc_2_sgl()` and `kfree_sgl()` allocate/free temporary coherent buffers and SGL descriptors.
- Query handlers fill ABI structures from `mptctl.h`: IOC info, target info, test info, event query/enable/report, HP host info, and HP target info.

## Control Flow

Module initialization registers the driver with the MPT base, registers the misc device, installs two reply callbacks, and registers reset/event handlers. Per-adapter probe initializes the `ioctl_cmds` mutex and completion.

For a normal ioctl, `mptctl_ioctl()` locks `mpctl_mutex`, copies the common ioctl header, verifies the adapter with `mpt_verify_adapter()`, rejects inactive controllers, and dispatches by command number. Read-only queries run directly. Commands that need IOC interrupts first acquire `ioc->ioctl_cmds.mutex` through `mptctl_syscall_down()`.

MPI command passthrough flow is:

1. Copy `struct mpt_ioctl_command` and obtain a free request frame.
2. Preserve the base-assigned `MsgContext`, copy the user MPI frame up to `dataSgeOffset`, then restore `MsgContext`.
3. Reject unsupported functions and validate SCSI-specific target, bus, sense, queue-tag, and direction fields for SCSI IO and RAID passthrough.
4. Allocate coherent data-out and data-in buffers as needed, copy outbound user data, and append SGEs.
5. Set `ioc->ioctl_cmds.msg_context`, mark status pending, submit through normal or high-priority/handshake task-management paths, and wait for completion.
6. On timeout, call `mptctl_timeout_expired()`, which attempts task management for SCSI/SAS operations and escalates to soft/hard reset.
7. Copy reply frame, sense, and inbound data back to user space, clear management status, free buffers, and free any unsubmitted frame.

Firmware download uses a similar management wait path but constructs an `MPI_FUNCTION_FW_DOWNLOAD` message and copies the user firmware image into temporary DMA fragments. Event processing raises `SIGIO` when enabled event types are logged or when persistent event `0x21` arrives, and `MPTEVENTREPORT` clears the read flag.

## Dependencies

This file depends on Linux miscdevice, fasync, compat, PCI, DMA, user-copy, mutex, completion, wait, SCSI host/device iteration, and the Fusion base APIs in `mptbase.h`. It depends on the ioctl ABI in `mptctl.h` and MPI command/page definitions from the base includes. HP info paths depend on `mpt_config()` and the toolbox ISTWI MPI request format.

## Integration Points

- Base driver: callback registration, device-driver registration, reset/event hooks, frame allocation/submission/freeing, config access, firmware memory helpers, IOC state and reset helpers.
- SCSI mid-layer: query paths iterate `ioc->sh`; passthrough SCSI requests use `VirtDevice`/`VirtTarget` and SCSI sense buffers.
- User ABI: every public operation is mediated by structures and ioctl numbers from `mptctl.h`.
- Firmware/event system: event log state lives in `MPT_ADAPTER`; fasync delivery depends on the base event path calling `mptctl_event_process()`.
- Compat path: `MPTCOMMAND32` and `MPTFWDOWNLOAD32` are translated before reusing the native command implementations.

## Risks

- The ioctl passthrough surface is large and security-sensitive: user-supplied message frames, SGE offsets, sizes, and pointers must remain tightly validated.
- Command completion races cross user context, interrupt callbacks, timeouts, task-management commands, and IOC reset handlers through shared `MPT_MGMT` status bits.
- Firmware download uses temporary DMA fragments and a custom SGL builder with limited chain support; large images can fail with `-EMLINK`.
- Some source anomalies in this snapshot, including duplicated `printk(` text and duplicated fields inherited from headers, are relevant for compiler research.
- `kfree_sgl()` assumes a non-null SGL pointer and interprets SGE flags while freeing; callers must avoid passing invalid partial allocations outside the intended cleanup path.
- Event notification uses a single global `async_queue`, while event flags are per IOC.

## Test and Build Signals

- Build with `CONFIG_COMPAT` and without it to cover the native and translated ioctl paths.
- Exercise `/dev/mptctl` query ioctls for IOC info revisions 0/1/2, target info, event query/report, and test info.
- Passthrough tests should cover no-data, data-in, data-out, SCSI IO, RAID passthrough, config, and rejected illegal MPI functions.
- Timeout/reset signals are successful completion wakeups, task-management fallback on SCSI timeouts, and `MPT_MGMT_STATUS_DID_IOCRESET` completion during reset.
- Firmware paths should verify success, invalid-function, busy, timeout, excessive-fragment, and user-copy failure cases.
