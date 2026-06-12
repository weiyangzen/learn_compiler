# Research: sources/linux/arch/arm/mach-shmobile/platsmp.c

## Purpose
This file provides the shared per-CPU hook installation mechanism used by mach-shmobile secondary boot paths. It is the C side of the dispatch-table protocol implemented in `headsmp.S`.

## Important APIs/Data Structures
The main API is `shmobile_smp_hook(unsigned int cpu, unsigned long fn, unsigned long arg)`. It writes the per-CPU `shmobile_smp_mpidr`, `shmobile_smp_fn`, and `shmobile_smp_arg` arrays exposed by the assembly file, with cache flushes before and after publication.

## Control Flow
The function first clears the target function entry, flushes caches to prevent a stale dispatch, writes the CPU's logical MPIDR mapping and the new function/argument pair, and flushes again. When hotplug is enabled, `shmobile_smp_cpu_can_disable()` simply returns true for any CPU.

## Dependencies
It depends on the assembly-defined global arrays from `headsmp.S` and on `cpu_logical_map()` from ARM SMP code. The flush ordering is essential because the target CPU may not yet participate in coherency.

## Integration Points
Every mach-shmobile SMP backend in this subset uses this helper to hand specific secondaries a boot or resume function. It is the shared publication mechanism behind APMU, SCU, suspend, and CPU-offline flows.

## Risks
The design is intentionally low-level and cache-sensitive. Missing or reordered flushes would manifest as secondary CPUs seeing stale hooks and dropping into the wrong path or the shared sleep loop.

## Test/Build Signals
Build success means the array symbols and cacheflush APIs resolve. Runtime confirmation comes from every secondary CPU path that depends on a published hook actually reaching the intended entry point.
