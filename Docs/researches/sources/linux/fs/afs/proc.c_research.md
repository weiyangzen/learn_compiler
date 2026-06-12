# Research: sources/linux/fs/afs/proc.c

## Purpose
`proc.c` implements the per-network-namespace `/proc/net/afs` interface used to inspect and configure AFS cells, root cell, VL servers, file servers, `@sys` substitutions, address preferences, and basic counters.

## Important APIs/Data Structures
- `afs_proc_init()` and `afs_proc_cleanup()` create/remove the per-net proc directory.
- `afs_proc_cell_setup()` and `afs_proc_cell_remove()` create/remove per-cell proc subtrees with `vlservers` and `volumes`.
- Seq operations expose cells, volumes, VL servers, file servers, and sysnames.
- Write handlers include `afs_proc_cells_write()`, `afs_proc_rootcell_write()`, `afs_proc_sysname_write()`, and the external `afs_proc_addr_prefs_write()`.
- `struct afs_vl_seq_net_private` stores the current VL server list during seq iteration.

## Control Flow
Initialization creates entries for `cells`, `rootcell`, `servers`, `stats`, `sysname`, and `addr_prefs`. Readers use RCU or locks to walk hlist-backed cell/server/volume lists and print stable snapshots. Writing `cells` currently supports `add <cell> <addr-list>` to preload a no-GC cell. Writing `rootcell` initializes the workstation cell only if unset. Writing `sysname` parses whitespace-separated substitutions, rejects recursive or path-like values, builds a replacement `afs_sysnames`, swaps it under `sysnames_lock`, and drops the old list.

## Dependencies
The file depends on procfs and seq_file helpers, RCU hlist iterators, network namespace seq private data, uaccess-buffer write plumbing supplied by proc helpers, AFS cell lookup/init, address preference logic, and RxRPC peer address formatting.

## Integration Points
`main.c` calls `afs_proc_init()`/`cleanup()` per net namespace. Cell creation/removal code calls `afs_proc_cell_setup()`/`remove()`. `internal.h` supplies no-op stubs when `CONFIG_PROC_FS` is disabled. Server and volume managers populate the proc hlists consumed here.

## Risks
Seq iteration must hold RCU or the correct lock while dereferencing mutable lists. Sysname replacement must free only dynamically allocated strings, not `afs_init_sysname` or the embedded blank string. User write parsing is simple and command-limited, so malformed commands return `-EINVAL`. A subtle build risk exists around duplicated table initializers or duplicated struct members if compiler warnings are promoted.

## Test/Build Signals
Build with `CONFIG_PROC_FS=y` exercises this file; without procfs, the stubs in `internal.h` must satisfy callers. Runtime signals include correct `/proc/net/afs/*` output, successful rootcell/cell/sysname writes, stable output during concurrent cell/server churn, and cleanup by `proc_remove()` without dangling per-cell directories.
