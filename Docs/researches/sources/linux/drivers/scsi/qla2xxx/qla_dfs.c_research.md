# Research: sources/linux/drivers/scsi/qla2xxx/qla_dfs.c

## Purpose

`qla_dfs.c` implements qla2xxx debugfs support. It exposes per-adapter diagnostics, target counters, firmware resource counts, FCE trace control/dump access, active target queue-pair control, and per-remote-port debug attributes under a driver debugfs root.

## Important APIs/Data Structures

- `qla2x00_dfs_setup()` and `qla2x00_dfs_remove()` create and tear down the adapter debugfs directory and files.
- `qla2x00_dfs_create_rport()` and `qla2x00_dfs_remove_rport()` manage per-remote-port directories below `rports/`.
- Generated debugfs attributes expose `fc_port` fields such as `disc_state`, `scan_state`, `fw_login_state`, `flags`, `nvme_flag`, generations, loop ID, port ID, and session kref.
- `dev_loss_tmo` is a read/write rport file for registered FC-NVMe targets and delegates updates to `nvme_fc_set_remoteport_devloss()` when NVMe-FC is enabled.
- `dfs_fce_ops` implements open/read/write/release for Fibre Channel Event trace inspection and user enable/disable.
- `qla_dfs_naqp` exposes target active queue-pair count for multi-queue-capable adapters.

## Control Flow

Setup first filters unsupported hardware generations, lazily creates the global `qla2xxx` debugfs root, creates one adapter directory named by `vha->host_str`, initializes `ha->fce_mutex`, and then creates individual files. Teardown removes every file if present, removes the rport subtree recursively, drops the adapter directory, decrements the global root count, and removes the root when the last adapter exits.

Read-only diagnostic show functions format current state into `seq_file`: target sessions walk `vha->vp_fcports` under the target session lock; target port database allocates a DMA GID list and calls firmware mailbox helpers; firmware resource counts query mailbox resource counters and optionally add driver-side IOCB/exchange estimates; target counters aggregate base and extra queue-pair counters. FCE open pauses tracing before the buffer is read, release re-enables tracing if it was paused, and write toggles user-owned trace allocation and firmware trace programming.

## Dependencies

The file depends on Linux debugfs and seq_file APIs, NVMe-FC for optional dev-loss timeout changes, DMA coherent allocation for GID list retrieval, qla mailbox helpers such as `qla24xx_gidlist_wait()` and `qla24xx_res_count_wait()`, FCE helpers, target-mode helpers, and hardware predicates like `IS_QLA27XX()` and `IS_QLA28XX()`.

## Integration Points

The exported setup/remove functions are declared in `qla_gbl.h` and are expected to be called from adapter probe/remove paths. Remote-port debugfs create/remove functions are declared in `qla_gbl.h` for discovery/session lifecycle code. The exposed files are operational integration points for debugging live adapters, including firmware resource pressure, FCE trace capture, target-mode accounting, and NVMe remote-port dev-loss tuning.

## Risks

Debugfs files expose live driver state with limited synchronization; several counters are explicitly estimates. FCE open/write/release must keep `ha->fce_mutex` ordering correct or tracing can be re-enabled while buffers are being inspected or freed. `qla_dfs_naqp_write()` changes active target queue-pair count and clears target queue-pair tables, so invalid permissions or missing validation could affect live I/O. Error handling around `debugfs_create_file()` is mostly best-effort, so callers should not assume every node exists.

## Test/Build Signals

Compile signals include `CONFIG_DEBUG_FS`, optional `CONFIG_NVME_FC`, and qla2xxx target/NVMe combinations. Runtime validation is mounting debugfs, confirming adapter and rport directories appear/disappear over probe, discovery, and removal, reading all diagnostic files without warnings, toggling `fce`, and checking `dev_loss_tmo` only works for registered FC-NVMe targets.
