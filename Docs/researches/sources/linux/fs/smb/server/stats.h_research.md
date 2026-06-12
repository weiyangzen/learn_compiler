# Research: sources/linux/fs/smb/server/stats.h

## Purpose
Provides lightweight KSMBD statistics counters and no-op fallbacks when procfs support is disabled.

## Important APIs/Data Structures
`enum` values identify counters for sessions, tree connects, total requests, read bytes, write bytes, and per-request command counters. `struct ksmbd_counters` wraps a `percpu_counter` array. Inline helpers include `ksmbd_counter_inc`, `ksmbd_counter_dec`, `ksmbd_counter_add`, `ksmbd_counter_sub`, `ksmbd_counter_inc_reqs`, and `ksmbd_counter_sum`.

## Control Flow
With `CONFIG_PROC_FS`, helpers update or sum per-CPU counters. Without procfs, all updates compile to empty functions and sums return zero.

## Dependencies
Depends on `percpu_counter` definitions when procfs is enabled and on a global `ksmbd_counters` object defined elsewhere in the server.

## Integration Points
VFS read/write paths update byte counters, command dispatch increments request counters, and proc reporting can read aggregate values. The request counter range is capped by `KSMBD_COUNTER_MAX_REQS`.

## Risks
Command IDs beyond `KSMBD_COUNTER_MAX_REQS` are intentionally ignored by `ksmbd_counter_inc_reqs`. Callers must pass valid enum indexes to the generic helpers because no bounds check is performed there.

## Test/Build Signals
Build both procfs and non-procfs configurations. Runtime signals include increasing read/write byte counters after file IO, session/tree counter changes, and stable behavior when command IDs exceed the per-request counter range.
