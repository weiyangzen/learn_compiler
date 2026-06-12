# Research: sources/linux/drivers/android/binder/stats.rs

## Purpose
This file tracks Binder command and return-code statistics for binderfs logs. It maintains both global counters and per-process counters for BC and BR traffic.

## Important APIs/Data Structures
- `GLOBAL_STATS`: module-wide `BinderStats`.
- `BinderStats { bc, br }`: fixed-size arrays of `Atomic<u32>` counters keyed by `_IOC_NR`.
- `inc_bc`, `inc_br`: increment helpers with bounds checks.
- `debug_print`: renders non-zero counters to a `SeqFile`.
- `strings` submodule: imports C string arrays `binder_command_strings` and `binder_return_strings` and converts them to Rust `&'static str`.

## Control Flow
This module is passive bookkeeping. Callers increment counters whenever they observe a BC or BR code. Later, binderfs stats views call `debug_print`, which walks both arrays and prints only counters greater than zero using the shared command/return string tables.

## Dependencies
- Depends on Binder constants from `defs`.
- Uses `_IOC_NR` to translate ioctl-like command values into indices.
- Imports string arrays exported by `rust_binder_events.c`.
- Used from `BinderReturnWriter` in `rust_binder_main.rs` and from process-level command handling elsewhere in the driver.

## Integration Points
- Global stats are shown in `rust_binder_stats_show_impl`.
- Per-process `BinderStats` are embedded in `Process` and printed by `Process::debug_print_stats`.
- The shared string tables keep stats output aligned with tracepoint naming.

## Risks
- Counter arrays are sized from the highest known BR/BC values; introducing new protocol codes without updating the counts and string tables will silently drop stats for those codes.
- Relaxed atomics are appropriate for counters, but readers should not assume strong ordering relative to protocol events.

## Test/Build Signals
- Build signals are linkage against `binder_command_strings` and `binder_return_strings`.
- Runtime validation includes non-zero command/reply counts appearing in binderfs `stats` output after issuing ioctls and processing transactions.
