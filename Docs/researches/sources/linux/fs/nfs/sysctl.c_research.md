# Research: sources/linux/fs/nfs/sysctl.c

## Purpose
This file registers the NFS client sysctl entries under `fs/nfs`. It exposes mountpoint expiry timeout and write congestion tuning to userspace.

## Important APIs/data structures
- `nfs_cb_sysctls` defines the sysctl table.
- `nfs_register_sysctl` registers `fs/nfs`.
- `nfs_unregister_sysctl` unregisters and clears the table header.
- Tunables target `nfs_mountpoint_expiry_timeout` and `nfs_congestion_kb`.

## Control flow
Filesystem registration in `super.c` calls `nfs_register_sysctl`; failure aborts NFS filesystem registration. On module exit or registration unwind, `nfs_unregister_sysctl` removes the table.

## Dependencies
The file depends on Linux sysctl infrastructure, `linux/nfs_fs.h` globals, and the writeback congestion variable defined in `write.c`.

## Integration points
`register_nfs_fs` and `unregister_nfs_fs` are the direct users. `nfs_congestion_kb` affects write congestion thresholds in `write.c`, and mountpoint timeout influences NFS automount expiry behavior elsewhere in the NFS client.

## Risks
The sysctls directly mutate global client behavior. Invalid registration must unwind cleanly to avoid stale proc/sys entries. `nfs_congestion_kb` values can affect writeback throttling and memory pressure.

## Test/build signals
Build coverage follows NFS client sysctl registration. Runtime signals include presence of `/proc/sys/fs/nfs/nfs_mountpoint_timeout` and `/proc/sys/fs/nfs/nfs_congestion_kb`, successful read/write of both values, and clean removal on module unload.
