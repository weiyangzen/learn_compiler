# Research: sources/linux/arch/powerpc/include/asm/cputhreads.h

## Purpose
Provides the topology helpers that map CPUs to cores, subcores, SMT siblings, and TLB-sharing sibling sets on PowerPC.

## Important APIs/data structures
Exports topology state like `threads_per_core`, `threads_per_subcore`, `threads_shift`, and `threads_core_mask`, plus helpers such as `cpu_nr_cores()`, `cpu_core_index_of_thread()`, `cpu_first_thread_of_core()`, `cpu_thread_in_core()`, `cpu_first_thread_sibling()`, `cpu_first_tlb_thread_sibling()`, `cpu_tlb_thread_sibling_step()`, `get_tensr()`, `book3e_start_thread()`, and `book3e_stop_thread()`.

## Control flow
The helpers derive topology by simple bit arithmetic on CPU IDs under the assumption of power-of-two threads per core. Special cases for `CPU_FTR_ARCH_300` with 8-thread cores alter the TLB-sharing sibling view to represent "big core" topology.

## Dependencies
Depends on `linux/cpumask.h` and `asm/cpu_has_feature.h`, with extra BookE usage in `get_tensr()`.

## Integration points
Used by SMP bring-up, IPI code, scheduler/topology decisions, and any arch code that needs to address sibling threads or TLB-sharing groups.

## Risks
The header explicitly documents that its arithmetic model is limited. Systems with irregular SMT topology would need a different implementation, so direct variable assumptions outside this API would be fragile.

## Test/build signals
Build signals are SMP and BookE compilation. Runtime confidence comes from correct core/thread mapping, doorbell targeting, and per-core management operations.
