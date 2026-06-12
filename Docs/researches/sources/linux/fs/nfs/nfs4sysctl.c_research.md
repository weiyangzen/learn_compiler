# Research: sources/linux/fs/nfs/nfs4sysctl.c

## Purpose

`nfs4sysctl.c` registers the small NFSv4 sysctl surface under `fs/nfs`. It exposes runtime tuning for the callback TCP port and idmapper cache timeout.

## Important APIs and Data Structures

- `nfs4_cb_sysctls[]` is the `struct ctl_table` array registered under `fs/nfs`.
- `nfs_callback_set_tcpport` backs `nfs_callback_tcpport`, uses mode `0644`, and is validated with `proc_dointvec_minmax`.
- `nfs_idmap_cache_timeout` backs `idmap_cache_timeout`, uses mode `0644`, and is handled by `proc_dointvec`.
- `nfs_set_port_min` and `nfs_set_port_max` bound callback port values to `0..65535`.
- `nfs4_register_sysctl()` installs the table with `register_sysctl()`.
- `nfs4_unregister_sysctl()` unregisters the table and clears the saved header pointer.

## Control Flow

At NFSv4 module initialization, `nfs4_register_sysctl()` calls `register_sysctl("fs/nfs", nfs4_cb_sysctls)`. If registration fails, it returns `-ENOMEM` to abort module initialization. During module exit, `nfs4_unregister_sysctl()` unregisters the saved table header and nulls it.

## Dependencies

The file depends on kernel sysctl infrastructure, callback configuration from `callback.h`, and idmapper configuration from `nfs4idmap.h`. It is called by `nfs4super.c` during NFSv4 module init and exit.

## Integration Points

The callback port sysctl affects NFSv4 callback setup used during client ID establishment in `nfs4state.c`. The idmap timeout affects NFSv4 name/group mapping behavior used elsewhere in the NFSv4 client. Failure to register this table prevents `init_nfs_v4()` from completing.

## Risks

- The sysctl table stores pointers to globals defined outside this file; their lifetime must exceed the table registration lifetime.
- `nfs4_unregister_sysctl()` assumes the saved header is valid or NULL-safe for unregistering in the init/exit sequence.
- Callback port changes can affect future callback service setup but do not by themselves repair existing callback connectivity.

## Test and Build Signals

Build requires sysctl and NFSv4 support. Runtime signals include `/proc/sys/fs/nfs/nfs_callback_tcpport` and `/proc/sys/fs/nfs/idmap_cache_timeout` appearing after module initialization, min/max validation rejecting invalid callback ports, and clean disappearance after module unload.
