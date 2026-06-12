# Research: sources/linux/arch/powerpc/include/asm/accounting.h

## Purpose
Defines the per-CPU bookkeeping structure used by PowerPC time accounting paths. It centralizes raw counters and snapshots needed to attribute user, system, interrupt, steal, and idle time.

## Important APIs/Data Structures
The key data structure is `struct cpu_accounting_data`, with fields such as `utime`, `stime`, `gtime`, `hardirq_time`, `softirq_time`, `steal_time`, `idle_time`, `starttime`, and scaled-cputime fields guarded by `CONFIG_ARCH_HAS_SCALED_CPUTIME`.

## Control Flow
No functions are defined here; runtime accounting code updates the structure across tick, interrupt, and user/kernel transitions. `starttime` and optional `startspurr` snapshots are the inputs later flushed into cumulative counters.

## Dependencies
Depends on generic kernel time-accounting code knowing this layout and on optional scaled-cputime support. The semantics also depend on timebase/SPURR sampling performed elsewhere in the architecture code.

## Integration Points
Integrated by scheduler and accounting code that stores one instance per CPU and periodically flushes deltas into generic cputime accounting. It is a data contract between architecture sampling code and generic accounting consumers.

## Risks
Counter width and sampling consistency matter; lost updates or inconsistent snapshot pairing would skew cpu accounting. Conditional fields also mean every user must compile with the same config assumptions.

## Test/Build Signals
Build signal is successful compilation of accounting users under both scaled and non-scaled configs. Runtime signals are sane `/proc/stat` style CPU time reporting and stable scheduler accounting on PowerPC.
