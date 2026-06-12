# Research: sources/linux/kernel/locking/lockdep_proc.c

## Purpose

`lockdep_proc.c` exposes lockdep state through procfs. It provides human-readable views of lock classes, cached chains, aggregate lockdep statistics, and optional lock contention timing data.

## Important APIs and data structures

- `/proc/lockdep` uses `lockdep_ops` and `l_show()` to list active lock classes, usage characters, dependency counts, and direct `locks_after` edges.
- `/proc/lockdep_chains`, under `CONFIG_PROVE_LOCKING`, uses `lockdep_chains_ops` and `lc_show()` to print cached chain context and each class in a chain.
- `/proc/lockdep_stats` uses `lockdep_stats_show()` to summarize class counts, usage categories, dependency pools, chain hlock allocation, stack traces, max depths, zapped classes, and `debug_locks`.
- `/proc/lock_stat`, under `CONFIG_LOCK_STAT`, uses `struct lock_stat_seq`, `struct lock_stat_data`, and `lockstat_ops` to snapshot, sort, and print per-class contention and hold-time statistics.
- Formatting helpers include `print_name()`, `lockdep_stats_debug_show()`, `seq_lock_time()`, `seq_stats()`, and `seq_header()`.
- `iterate_lock_classes()` walks the `lock_classes[]` array using `max_lock_class_idx` and `lock_classes_in_use` rather than following mutable class lists.

## Control flow

`lockdep_proc_init()` registers proc entries at init time. Reads of `/proc/lockdep` start at an index in `lock_classes[]`, skip unused class slots, print class identity, optional debug op counts, dependency counts, usage chars, class name, and direct outgoing dependencies. Reads of `/proc/lockdep_chains` begin with a header token, then use `lockdep_next_lockchain()` to iterate active chain slots and `lock_chain_get_class()` to resolve chain hlock entries.

`lockdep_stats_show()` scans active classes and counts unused, uncategorized, hardirq/softirq/IRQ safe and unsafe states, including read variants. It then prints pool use and debug counters. For lock statistics, `lock_stat_open()` allocates a vmalloc snapshot, copies stats with `lock_stats()`, sorts by total contention, and stores the snapshot in the seq file. `lock_stat_write()` clears stats when the first written byte is `0`, and `lock_stat_release()` frees the vmalloc snapshot.

## Dependencies

The file depends on procfs, seq_file, sorting, vmalloc, user access helpers, kallsyms, division helpers, and debug lock state. It consumes internal lockdep globals and helpers from `lockdep_internals.h`, and it requires the core implementation in `lockdep.c` for class arrays, chain iteration, dependency counting, usage strings, and lock-stat snapshots.

## Integration points

The proc entries are read-only except `/proc/lock_stat`, which is writable by root to reset lock statistics. The output is a diagnostic integration point for kernel developers, lockdep selftests, torture tests, and automated health checks. It must tolerate class removal and RCU-protected state by iterating arrays and checking active bitmaps.

## Risks

The proc views intentionally iterate without holding the global lockdep graph lock, so they can observe changing state and must avoid mutable lists where possible. Lock-stat snapshots can be large because they allocate `MAX_LOCKDEP_KEYS` entries with `vmalloc()`. Name formatting truncates class names to fit lock-stat columns and has a noted limitation for multi-digit name versions. Output fields are conditional on config options, so scripts must not assume all files or columns exist.

## Test/build signals

Build signals depend on `CONFIG_PROVE_LOCKING`, `CONFIG_LOCK_STAT`, `CONFIG_DEBUG_LOCKDEP`, and `CONFIG_TRACE_IRQFLAGS`. Runtime signals include the presence and readable output of `/proc/lockdep`, `/proc/lockdep_stats`, optional `/proc/lockdep_chains`, and optional `/proc/lock_stat`; writing `0` to `/proc/lock_stat` should clear accumulated contention statistics.
