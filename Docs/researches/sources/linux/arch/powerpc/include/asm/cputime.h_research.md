# Research: sources/linux/arch/powerpc/include/asm/cputime.h

## Purpose
Implements native virtual CPU accounting hooks for PowerPC when accounting is done in timebase units rather than generic jiffies.

## Important APIs/data structures
Important items are `cputime_to_nsecs()`, `get_accounting()`, `raw_get_accounting()`, `account_cpu_user_entry()`, `account_cpu_user_exit()`, and `account_stolen_time()`. The code assumes a `struct cpu_accounting_data` reachable through PACA on PPC64 or `thread_info` on PPC32.

## Control flow
On user entry, the current task's accounting state accumulates elapsed user time and resets `starttime`; on user exit, it accumulates system time and resets `starttime_user`. On SPLPAR systems, `account_stolen_time()` compares cached DTL indices against the lppaca value and triggers `pseries_accumulate_stolen_time()` when needed. When native accounting is disabled, all hooks collapse to no-ops.

## Dependencies
Depends on `linux/types.h`, `linux/time.h`, `asm/div64.h`, `asm/time.h`, `asm/param.h`, and `asm/firmware.h`, plus PACA/lppaca definitions from includers.

## Integration points
Used in low-level entry/exit and scheduler/accounting code on PowerPC.

## Risks
These hooks run in notrace contexts and on task-switch-sensitive state. Incorrect PACA/thread_info selection or stale stolen-time logic would skew kernel accounting rather than fail loudly.

## Test/build signals
Build coverage comes from native virt-accounting configs. Runtime confidence comes from scheduler accounting sanity, CPU time reporting, and stolen-time behavior on shared-processor LPAR systems.
