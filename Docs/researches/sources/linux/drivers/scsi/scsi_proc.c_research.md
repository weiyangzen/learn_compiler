# Research: sources/linux/drivers/scsi/scsi_proc.c

## Purpose

`scsi_proc.c` implements the legacy `/proc/scsi` interface. It exposes attached SCSI devices, per-host driver proc entries, and write commands for adding or removing single devices by host/channel/id/lun.

## Important APIs/data structures

- `proc_scsi`: root `/proc/scsi` directory entry.
- `struct scsi_proc_entry`: maps a `scsi_host_template` to its proc directory and reference count.
- `scsi_proc_list` plus `global_host_template_mutex`: protected registry of host-template proc directories.
- Exported helpers: `scsi_template_proc_dir()`, `scsi_proc_hostdir_add()`, `scsi_proc_hostdir_rm()`, `scsi_proc_host_add()`, `scsi_proc_host_rm()`, `scsi_init_procfs()`, and `scsi_exit_procfs()`.
- Proc operations: `proc_scsi_ops` for per-host files and `scsi_scsi_proc_ops` for `/proc/scsi/scsi`.

## Control flow

Initialization creates `/proc/scsi` and `/proc/scsi/scsi`. Host-template registration creates one directory per template that provides `show_info`; host add creates a numeric file for each `Scsi_Host` under that template directory. Reads from per-host files call the low-level driver's `show_info`, while writes call `write_info` after copying up to `PROC_BLOCK_SIZE` from userspace.

`/proc/scsi/scsi` reads iterate over `scsi_bus_type` devices through seq_file callbacks and print attached SCSI device identity fields. Writes parse `scsi add-single-device H C I L` or `scsi remove-single-device H C I L`. Additions use a transport `user_scan` callback if present, otherwise `scsi_scan_host_selected()`. Removal looks up the exact `scsi_device`, calls `scsi_remove_device()`, and drops references.

## Dependencies

The file depends on procfs, seq_file, user-copy helpers, SCSI host/device APIs, SCSI transport hooks, `scsi_bus_type`, and scan/removal helpers declared in `scsi_priv.h`. It also includes `scsi_logging.h`, although this file mostly uses direct printk helpers.

## Integration points

`scsi_priv.h` exposes procfs functions behind `CONFIG_SCSI_PROC_FS`. The scan integration reaches `scsi_scan.c` through `scsi_scan_host_selected()`. Removal integrates with `scsi_sysfs.c` through `scsi_remove_device()`. Per-driver host proc files rely on callbacks in `scsi_host_template`.

## Risks

This is a legacy administrative interface with string parsing and direct device mutation. It has strict page-size and proc block limits but still relies on simple positional parsing. Host template directory lifetime is guarded by a mutex and `present` count; incorrect pairing of add/remove would leak or prematurely remove proc entries. Manual add/remove paths can race with scanning or removal unless lower layers enforce their own locks.

## Test/build signals

Build requires `CONFIG_SCSI_PROC_FS`. Runtime validation includes presence of `/proc/scsi/scsi`, correct "Attached devices" seq output, successful per-host proc entry creation for templates with `show_info`, and expected add/remove behavior through the documented echo commands.
