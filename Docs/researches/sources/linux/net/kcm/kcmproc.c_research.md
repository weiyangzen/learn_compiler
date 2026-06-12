# Research: sources/linux/net/kcm/kcmproc.c

## Purpose
Provides per-network-namespace procfs reporting for KCM multiplexors, KCM sockets, psocks, and aggregate KCM/stream-parser statistics.

## Important APIs/Data Structures
- `kcm_seq_ops` iterates `struct kcm_mux` entries under RCU for `/proc/net/kcm`.
- `kcm_stats_seq_show()` aggregates mux, psock, and stream parser stats for `/proc/net/kcm_stats`.
- `struct kcm_proc_mux_state` stores seq-file private state.
- `kcm_net_ops` registers proc entries per network namespace.
- `kcm_proc_init()` and `kcm_proc_exit()` register/unregister the proc pernet subsystem.

## Control Flow
When procfs is enabled, per-net init creates `kcm_stats` and `kcm` under `net->proc_net`, rolling back `kcm_stats` if `kcm` creation fails. The seq iterator uses RCU to walk `knet->mux_list`. Display formatting prints a global mux header, then for each mux takes `mux->lock` and emits mux summary, KCM socket status, and psock status. The aggregate stats path locks `knet->mutex`, folds saved aggregate stats and live mux/psock/stream-parser stats, unlocks, and prints two tabular sections.

## Dependencies
Depends on procfs, seq_file, per-net operations, KCM data structures/stat helpers from `net/kcm.h`, RCU list traversal, and TCP/socket queue accounting.

## Integration Points
Called by `kcm_init()` and `kcm_exit()` in `kcmsock.c`. Reads live data owned and mutated by the KCM socket/mux implementation. Exposes user-visible `/proc/net/kcm` and `/proc/net/kcm_stats`.

## Risks
The proc iterators mix RCU, per-net mutexes, and mux spinlocks; formatting must not dereference freed mux or psock state. Statistics are snapshots and can race with live updates, so locking choices are important. The local snapshot contains a duplicated `&psock_stats);` line in aggregation, which is a build/source risk.

## Test/Build Signals
Build signals are `CONFIG_AF_KCM` with `CONFIG_PROC_FS`. Runtime signals include creation/removal of `/proc/net/kcm` and `/proc/net/kcm_stats` per namespace, readable output while KCM sockets attach/unattach psocks, and clean teardown when namespaces or the module exit.
