# Research: sources/linux/arch/s390/kernel/diag/diag.c

## Purpose
This file is the central s390 diagnose-call support layer. It wraps a set of DIAG instructions, maintains per-CPU usage statistics, and exposes those statistics through debugfs.

## Important APIs/data structures
Key data structures are `struct diag_stat`, `struct diag_desc`, the `diag_map[]` description table, and the `diag_amode31_ops` dispatch table for AMODE31 helper implementations. Important APIs are `diag_stat_inc()`, `diag_stat_inc_norecursion()`, `diag0c()`, `diag14()`, `diag204()`, `diag210()`, `diag8c()`, `diag224()`, `diag26c()`, and `diag49c()`. The debugfs-facing statistics path uses `show_diag_stat_*()` and `show_diag_stat_init()`.

## Control flow
At boot, `show_diag_stat_init()` registers a read-only `diag_stat` debugfs file. Each wrapped DIAG entry point increments its per-CPU statistic and optional tracepoint before issuing the actual instruction or AMODE31 helper call. Some wrappers perform extra pre/post work: `diag14()` conditionally translates virtual addresses to physical based on subcode, `diag204()` validates vmalloc/page alignment and maps vmalloc addresses to physical for subcode STIB4, and `diag210()`/`diag8c()` serialize access through temporary AMODE31 buffers under a spinlock.

## Dependencies
It depends on debugfs, seq_file, percpu storage, tracepoints (`asm/trace/diag.h`), AMODE31 helper entry points from `entry.h`, and low-level DIAG instruction support.

## Integration points
This file is the shared backend for other s390 components in this work item, including DIAG 320/324/310 callers and CP command helpers. It also integrates with tracing and debugfs observability.

## Risks
Address translation rules are DIAG/subcode-specific, so wrappers must preserve exact semantics. The AMODE31 temporary-buffer paths are serialized for correctness; removing that would risk cross-call corruption. Because these are raw privileged instructions, wrong argument preparation usually yields machine- or hypervisor-specific failures.

## Test/build signals
There are no direct tests. Runtime validation includes readable `diag_stat` output, expected tracepoint events, and successful execution of the wrapped diagnose functions by higher-level callers.
