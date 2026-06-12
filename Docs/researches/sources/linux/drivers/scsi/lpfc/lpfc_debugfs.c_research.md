# Research: sources/linux/drivers/scsi/lpfc/lpfc_debugfs.c

## Purpose

`lpfc_debugfs.c` implements the LPFC driver's optional debugfs and diagnostic surface. When `CONFIG_SCSI_LPFC_DEBUG_FS` is enabled, it exposes per-HBA and per-vport files under `/sys/kernel/debug/lpfc/fnX/vportY`, plus an SLI4-only `iDiag` directory for low-level adapter diagnostics. Outside the debugfs configuration block, the file also provides queue dump helpers used by instrumented debug paths.

The file is not part of normal I/O submission logic. Its role is observability and manual diagnostics: trace buffers, node lists, SCSI/NVME/NVMET counters, timing histograms, queue state, congestion information, firmware RAS logs, DIF error injection controls, and direct diagnostic access to PCI config, BAR, queue, doorbell, control, mailbox, and extent state.

## Important APIs And Data Structures

Primary exported or cross-file-visible routines:

- `lpfc_debugfs_initialize(struct lpfc_vport *vport)` creates debugfs directories, files, and trace buffers for an HBA/vport.
- `lpfc_debugfs_terminate(struct lpfc_vport *vport)` removes debugfs entries and frees trace buffers when vports or HBAs are torn down.
- `lpfc_debugfs_disc_trc(...)`, `lpfc_debugfs_slow_ring_trc(...)`, and `lpfc_debugfs_nvme_trc(...)` append formatted entries to in-memory circular trace buffers.
- `lpfc_io_ktime(struct lpfc_hba *phba, struct lpfc_io_buf *lpfc_cmd)` folds per-I/O timestamp segments into HBA timing counters.
- `lpfc_idiag_mbxacc_dump_bsg_mbox(...)` and `lpfc_idiag_mbxacc_dump_issue_mbox(...)` dump selected mailbox payloads when idiag mailbox dump commands are armed.
- `lpfc_debug_dump_all_queues(struct lpfc_hba *phba)` prints all major SLI4 queues to the kernel log.

The central local data structure is `struct lpfc_debug`, allocated per open debugfs file and stored in `file->private_data`. It carries the inode private pointer, last operation type, a generated output buffer, and output length. Trace entries use `struct lpfc_debugfs_trc` and `struct lpfc_debugfs_nvmeio_trc`, defined in the header. The file also uses one global `struct lpfc_idiag idiag`, making idiag commands shared driver-wide rather than per-open.

Important file-operation tables map debugfs files to handlers: `lpfc_debugfs_op_disc_trc`, `lpfc_debugfs_op_nodelist`, `lpfc_debugfs_op_multixripools`, `lpfc_debugfs_op_hbqinfo`, `lpfc_debugfs_ras_log`, `lpfc_debugfs_op_nvmestat`, `lpfc_debugfs_op_scsistat`, `lpfc_debugfs_op_ioktime`, `lpfc_debugfs_op_nvmeio_trc`, `lpfc_debugfs_op_hdwqstat`, `lpfc_debugfs_op_dif_err`, `lpfc_debugfs_op_slow_ring_trc`, and the idiag operations for `pciCfg`, `barAcc`, `queInfo`, `queAcc`, `drbAcc`, `ctlAcc`, `mbxAcc`, and `extAcc`.

## Control Flow

Initialization starts in `lpfc_debugfs_initialize()`. It returns immediately if debugfs is disabled by module parameter. Otherwise it creates the global `lpfc` root, then `fn<brd_no>` for the physical HBA, then `vport<vpi>` for each vport. Per-HBA files include `multixripools`, `cgn_buffer`, `rx_monitor`, `ras_log`, `hbqinfo`, optional `lockstat`, SLI3-only SLIM dump files, DIF error injection files, `slow_ring_trace`, and `nvmeio_trc`. Per-vport files include `discovery_trace`, `nodelist`, `nvmestat`, `scsistat`, `ioktime`, and `hdwqstat`. For SLI4 physical-port setup it also creates `iDiag` files.

Most ordinary debugfs reads follow a snapshot pattern:

1. An `open` handler allocates `struct lpfc_debug` and a fixed-size buffer.
2. A data builder such as `lpfc_debugfs_nodelist_data()`, `lpfc_debugfs_nvmestat_data()`, or `lpfc_debugfs_hdwqstat_data()` formats current driver state into that buffer.
3. The generic `lpfc_debugfs_read()` serves the snapshot with `simple_read_from_buffer()`.
4. `lpfc_debugfs_release()` frees the snapshot.

Trace writes from driver code append to circular buffers with atomic counters. Discovery trace output is filtered by `lpfc_debugfs_mask_disc_trc`; slow-ring and NVME I/O traces are HBA-scoped. On read, trace dumpers start after the most recent index and wrap so output appears oldest-to-newest.

Writable ordinary debugfs files mutate counters or controls. `multixripools` accepts `clear`; `nvmestat` and `scsistat` accept reset/zero commands for statistics; `ioktime` accepts `on`, `off`, and `zero`; `nvmeio_trc` accepts `on`, `off`, or a new power-of-two trace size while tracing is off; `hdwqstat` accepts mode-specific on/off and zero commands; DIF error files set error-injection counters, LBA, NPort ID, and WWPN.

The idiag flow is command-armed. A write to an idiag file is parsed by `lpfc_idiag_cmd_get()` into the global `idiag.cmd`. The write handler validates opcode and arguments, and either immediately performs a write/set/clear operation or stores enough command state for a later read. A subsequent read handler uses `idiag.cmd`, `idiag.offset`, and sometimes `idiag.ptr_private` to format the requested state. Browse-style reads remember progress in `idiag.offset.last_rd`.

Termination in `lpfc_debugfs_terminate()` frees the vport discovery trace, removes the vport directory, and when the last vport for an HBA is gone, frees HBA trace buffers and removes the HBA and global root directories.

## Dependencies

This file depends on Linux kernel debugfs, module parameters, user-copy helpers, PCI config-space helpers, MMIO register accessors, spinlocks, atomics, list iteration, vmalloc/kmalloc allocation APIs, and SCSI/FC/NVME transport types. It includes the LPFC core headers for HBA/vport structures, SLI3/SLI4 queue layouts, mailbox definitions, discovery node structures, NVME/NVMET state, logging, and compatibility helpers.

Important LPFC data dependencies include `struct lpfc_hba`, `struct lpfc_vport`, `struct lpfc_nodelist`, `struct lpfc_queue`, SLI4 hardware queue arrays, RAS firmware log buffers, congestion-management buffers, RX monitor state, FC4 control statistics, NVMET target counters, and per-CPU HDWQ statistics.

## Integration Points

The debugfs tree is integrated with HBA/vport lifetime through `lpfc_debugfs_initialize()` and `lpfc_debugfs_terminate()`, which are expected to be called by broader LPFC initialization and teardown code. Runtime tracing is integrated by call sites elsewhere in the driver that invoke the `lpfc_debugfs_*_trc()` helpers or the `lpfc_nvmeio_data()` macro.

The nodelist report integrates discovery state with transport state: it walks `vport->fc_nodes`, reports `struct lpfc_nodelist` fields from `lpfc_disc.h`, and augments the output with NVME local and remote port state when present. The statistic files integrate with SCSI/NVME/NVMET I/O paths through counters maintained in HBA, vport, lport, targetport, and hardware queue structures.

The idiag files integrate directly with hardware-facing state. `pciCfg` uses PCI config accessors; `barAcc`, `drbAcc`, and `ctlAcc` use MMIO reads/writes; `queAcc` reads or edits queue entries; `mbxAcc` arms mailbox dumps consumed by mailbox issue and BSG mailbox dump helpers; `extAcc` queries SLI4 resource extent helpers.

## Risks

The highest-risk surface is idiag. Several files can write PCI config space, BAR registers, queue entries, doorbell registers, and control registers from debugfs. The code performs range and argument validation, but successful writes can still disturb live hardware state. The global `idiag` object is also shared across files and opens, so concurrent idiag sessions can overwrite command state or offsets.

Several ordinary debugfs controls also mutate live driver state. DIF injection entries can intentionally corrupt guard/application/reference checks for testing. Statistics reset paths zero counters without broad locking. `nvmeio_trc_write()` frees and reallocates the trace buffer while tracing is required to be off, so callers must respect that protocol.

Snapshot generation can race with live driver updates. Some paths hold locks while walking lists or reading register windows, but many statistics are read locklessly or use atomics only for individual counters. Output should be treated as diagnostic telemetry, not a consistent transaction.

Buffer sizing is fixed for most files. The code uses `scnprintf()`, `strlcat()`, and truncation messages in many paths, but large configurations can still produce truncated diagnostics. Trace depth module parameters are rounded down to powers of two because ring indexes use bit masking.

## Test And Build Signals

This file is gated by `CONFIG_SCSI_LPFC_DEBUG_FS` for the debugfs implementation. A build without that config should still compile the always-present queue dump helpers and the no-op tracing wrappers from the header.

Useful build signals are successful compilation of the LPFC driver with debugfs enabled and disabled, because many routines and structures are inside conditional compilation blocks. Runtime validation would require mounting debugfs, loading the driver, checking that `/sys/kernel/debug/lpfc/fnX/vportY` and `iDiag` appear for supported hardware, reading each snapshot file, and exercising benign writes such as statistic reset commands. Destructive idiag and DIF injection commands should only be validated in controlled hardware test environments.
