# Research: sources/linux/fs/smb/client/cifs_debug.c

## Purpose
This file implements CIFS debug dumping and `/proc/fs/cifs` interfaces. It exposes connection/session/share state, open files, cached directories, statistics, security flags, debug toggles, lookup/cache toggles, mount parameter metadata, and optional SMB Direct/DFS/SWN views.

## Important APIs/Data Structures
- `cifs_dump_mem` and `cifs_dump_mids` are low-level debug dump helpers.
- Proc show functions include `cifs_debug_data_proc_show`, `cifs_debug_files_proc_show`, `cifs_debug_dirs_proc_show`, `cifs_stats_proc_show`, and mount/toggle/security show functions.
- Proc write handlers reset stats, drop cached dirs, and update globals such as `cifsFYI`, `traceSMB`, `linuxExtEnabled`, `lookupCacheEnabled`, and `global_secflags`.
- `cifs_proc_init` and `cifs_proc_clean` create and remove `/proc/fs/cifs` entries.
- Helper functions format tcons, channels, interfaces, compression algorithms, and cipher algorithms.

## Control Flow
When procfs support is enabled, `cifs_proc_init` creates the `fs/cifs` directory and individual proc entries. Most entries are `single_open`/`seq_file` based. DebugData walks `cifs_tcp_ses_list`, skips channel-only server objects, prints server state, sessions, channels, shares, interfaces, pending MIDs, compression/encryption, and finally witness registrations. `open_files` walks servers, sessions, tcons, and open file lists while holding relevant locks, printing FIDs and lease state. `open_dirs` prints cached directory FIDs and can invalidate all cached dirs when written with `0` under `CONFIG_CIFS_DEBUG`.

Stats writes parse a boolean and reset global and per-server/tcon counters. SecurityFlags writes parse boolean or numeric input, validate against `CIFSSEC_MASK`, normalize MUST flags, and update global security policy.

## Dependencies
The file depends on procfs, seq_file, CIFS global server/session/tcon lists, SMB Direct debug hooks, DFS cache proc ops, SWN dump APIs, cached directory state, mount parameter specs, Kconfig feature blocks, locks, atomics, and uaccess parsing helpers.

## Integration Points
It is the primary human-readable introspection surface for the CIFS client. It consumes cached-dir APIs, SWN APIs, server operation callbacks such as `dump_share_caps`, `print_stats`, and `clear_stats`, and seq_file helpers from `fs/seq_file.c`.

## Risks
The code walks many global mutable lists; lock ordering and avoiding stale session/tcon objects are critical. Proc write handlers mutate global behavior and security policy, so parsing and validation must remain strict. Debug output can expose sensitive information, especially with key-dump related configs elsewhere. Feature ifdefs must keep proc creation and removal symmetric.

## Test/Build Signals
Build signals include `CONFIG_PROC_FS`, `CONFIG_CIFS_DEBUG`, `CONFIG_CIFS_DEBUG2`, `CONFIG_CIFS_STATS2`, `CONFIG_CIFS_DFS_UPCALL`, `CONFIG_CIFS_SMB_DIRECT`, `CONFIG_CIFS_SWN_UPCALL`, and `CONFIG_CIFS_COMPRESSION`. Runtime signals include reading all proc files, resetting stats, toggling debug flags, changing security flags, dropping cached dirs, and module unload cleanup without stale proc entries.
