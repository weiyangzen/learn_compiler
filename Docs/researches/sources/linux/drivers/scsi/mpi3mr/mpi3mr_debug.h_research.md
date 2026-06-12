# Research: sources/linux/drivers/scsi/mpi3mr/mpi3mr_debug.h

## Purpose
Defines mpi3mr debug-level bit masks, controller-prefixed logging macros, category-gated debug print macros, SCSI command debug printing, and inline helpers to dump message or memory buffers as little-endian 32-bit words.

## Important APIs/Data Structures
Debug level constants include event, event work task, init, exit, task management, reset, SCSI error/info, reply, config error/info, transport error/info, BSG error/info, generic debug, and scatter-gather debug bits. Logging macros `ioc_err`, `ioc_notice`, `ioc_warn`, and `ioc_info` prefix messages with `ioc->name`. Category macros such as `dprint_event_th`, `dprint_event_bh`, `dprint_init`, `dprint_exit`, `dprint_tm`, `dprint_reply`, `dprint_reset`, `dprint_scsi_info`, `dprint_scsi_err`, `dprint_bsg_info`, `dprint_bsg_err`, `dprint_cfg_info`, `dprint_cfg_err`, `dprint_transport_info`, and `dprint_transport_err` print only when the corresponding `ioc->logging_level` bit is enabled.

Inline helpers `dprint_dump` and `dprint_dump_req` print buffers as dwords after converting each `__le32` with `le32_to_cpu`. `dprint_scsi_command` delegates to `scsi_print_command` when the requested log-level bit is enabled.

## Control Flow
The macros evaluate the controller logging mask at the call site and call the relevant `pr_*` function only when enabled. The dump helpers divide the supplied size by four, print an optional label, and emit eight dwords per output line until the requested buffer is exhausted.

## Dependencies
Depends on Linux printk APIs, `scsi_print_command`, endian conversion helpers, and callers providing an `ioc` pointer with `name` and `logging_level` fields matching `struct mpi3mr_ioc`. It is included by `mpi3mr.h`, so most driver files can use these macros without including it directly.

## Integration Points
`mpi3mr_app.c` uses BSG, init, reset, and event debug macros throughout diagnostic buffer and BSG command handling, and uses `dprint_dump` for BSG request and management-command dumps. Other mpi3mr implementation files use the same category bits to expose runtime diagnostics controlled through the `logging_level` sysfs attribute implemented in `mpi3mr_app.c`.

## Risks
The macros assume the `ioc` argument is valid and has a non-NULL name field; using them before controller naming or after teardown could produce bad logging or crashes. Dump helpers trust the caller-supplied pointer and size and truncate byte counts to dwords, so callers must avoid dumping invalid memory or leaking sensitive data. High-volume categories can flood the kernel log, especially reply, event, SCSI, and SG debugging.

## Test/Build Signals
Build signals are compile-time use from files including `mpi3mr.h`. Runtime checks should toggle the `logging_level` sysfs attribute and confirm category-specific messages appear only for enabled bits. Exercise BSG passthrough debug dumping, SCSI command printing, init/reset logs, and event logs while ensuring disabled debug categories do not emit noisy output.
