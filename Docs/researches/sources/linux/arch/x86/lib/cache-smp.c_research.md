# Research: sources/linux/arch/x86/lib/cache-smp.c

## Purpose
Wraps x86 cache-writeback instructions in SMP fan-out helpers so callers can flush caches on one CPU, all CPUs, or a CPU mask.

## Important APIs/Data Structures
- Exports `wbinvd_on_cpu()`, `wbinvd_on_all_cpus()`, `wbinvd_on_cpus_mask()`, `wbnoinvd_on_all_cpus()`, and `wbnoinvd_on_cpus_mask()`.
- Static callbacks `__wbinvd()` and `__wbnoinvd()` are the per-CPU functions passed into the SMP helpers.

## Control Flow
- Public helpers simply dispatch the static callback through `smp_call_function_single()`, `on_each_cpu()`, or `on_each_cpu_mask()` with synchronous completion enabled.

## Dependencies
- Includes `linux/smp.h`, `linux/export.h`, and `linux/kvm_types.h`.
- Depends on architecture instructions `wbinvd()` and `wbnoinvd()`.

## Integration Points
- Exported symbols are available to generic kernel users and KVM-specific consumers via `EXPORT_SYMBOL_FOR_KVM`.
- Used where software needs coherent cache flushes around virtualization, firmware interaction, or special device flows.

## Risks
- These helpers execute heavyweight global cache operations and can stall the system if called too often.
- Synchronous cross-CPU calls assume target CPUs are online and responsive; misuse in fragile contexts can deadlock or amplify latency.

## Test/Build Signals
- Only built when `CONFIG_SMP` enables `cache-smp.o`.
- Validation is mostly architectural/runtime: successful export, no deadlocks, and correct cache-coherency behavior on SMP systems.
