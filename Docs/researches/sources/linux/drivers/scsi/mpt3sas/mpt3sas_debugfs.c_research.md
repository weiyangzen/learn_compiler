# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_debugfs.c

## Purpose

`mpt3sas_debugfs.c` implements a small debugfs interface for MPT3SAS adapters. It creates a global `mpt3sas` debugfs directory, creates one per-adapter directory named after the SCSI host number, exposes a raw `ioc_dump` file containing the in-memory `struct MPT3SAS_ADAPTER`, and exposes a read-only `host_recovery` byte.

This is a diagnostic-only interface intended for kernel/debug environments rather than a stable user ABI.

## Important APIs/Data Structures

- `static struct dentry *mpt3sas_debugfs_root` stores the top-level debugfs directory.
- `_debugfs_iocdump_open()` allocates a `struct mpt3sas_debugfs_buffer`, stores the adapter pointer as `debug->buf`, records `sizeof(struct MPT3SAS_ADAPTER)` as the readable length, and attaches it to `file->private_data`.
- `_debugfs_iocdump_read()` reads from `file->private_data` with `simple_read_from_buffer()`.
- `_debugfs_iocdump_release()` frees the per-open debug buffer wrapper.
- `mpt3sas_debugfs_iocdump_fops` wires open/read/release callbacks for the `ioc_dump` file.
- `mpt3sas_init_debugfs()` creates the global `mpt3sas` directory.
- `mpt3sas_exit_debugfs()` removes the global tree recursively.
- `mpt3sas_setup_debugfs(struct MPT3SAS_ADAPTER *ioc)` creates per-adapter debugfs entries: `scsi_host<host_no>/ioc_dump` and `scsi_host<host_no>/host_recovery`.
- `mpt3sas_destroy_debugfs(struct MPT3SAS_ADAPTER *ioc)` removes an adapter's debugfs subtree recursively.

## Control Flow

Driver initialization calls `mpt3sas_init_debugfs()` to create the global root. When an adapter is set up, `mpt3sas_setup_debugfs()` builds the per-host directory name from `ioc->shost->host_no`, creates the directory under the global root, then creates `ioc_dump` with custom file operations and `host_recovery` with `debugfs_create_u8()`.

When a user opens `ioc_dump`, the open handler allocates a tiny wrapper object and points it at the live adapter object. Reads copy bytes from that live object through `simple_read_from_buffer()`, using the current file offset. Release frees only the wrapper; it does not own or copy the adapter memory. Adapter teardown calls `mpt3sas_destroy_debugfs()`, and driver unload calls `mpt3sas_exit_debugfs()`.

## Dependencies

This file depends on Linux debugfs, file operations, simple buffer reads, kernel allocation/free helpers, SCSI host structures, PCI device logging, and `mpt3sas_base.h` for `struct MPT3SAS_ADAPTER` and `struct mpt3sas_debugfs_buffer`. It also includes SCSI and PCI headers because it reaches through adapter fields such as `ioc->shost`, `ioc->pdev`, `ioc->debugfs_root`, `ioc->ioc_dump`, and `ioc->shost_recovery`.

## Integration Points

- The driver's module or core initialization path must call `mpt3sas_init_debugfs()` before per-adapter setup and `mpt3sas_exit_debugfs()` at unload.
- Per-adapter probe/setup calls `mpt3sas_setup_debugfs(ioc)` after `ioc->shost` and debugfs fields are available.
- Per-adapter teardown calls `mpt3sas_destroy_debugfs(ioc)` to remove the host-specific directory.
- External users interact through debugfs paths under `mpt3sas/scsi_host<host_no>/`.

## Risks

- `ioc_dump` exposes raw kernel structure bytes, including pointers and transient state. That is acceptable only under debugfs assumptions, but it should not be treated as stable or safe for unprivileged consumption.
- The read buffer points directly at the live `ioc`; there is no snapshot. Concurrent adapter updates can produce inconsistent dumps.
- Lifetime depends on debugfs removal preventing new accesses and open-file lifetime interactions being safe for the adapter object. A reader holding `ioc_dump` across teardown could be sensitive to adapter lifetime rules outside this file.
- Failure after creating the per-adapter directory but before creating all files removes only `ioc->debugfs_root` with `debugfs_remove()` in the `ioc_dump` failure path; normal teardown uses recursive removal.

## Test/Build Signals

Build signals include successful compilation when debugfs and the MPT3SAS base structures are available. Runtime signals include creation of the top-level `mpt3sas` directory, per-host `scsi_hostN` directories, a readable `ioc_dump` file of `sizeof(struct MPT3SAS_ADAPTER)` bytes, a readable `host_recovery` u8 file, and clean removal of adapter and global debugfs directories during teardown.
