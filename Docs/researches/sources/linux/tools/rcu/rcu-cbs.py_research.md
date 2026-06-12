# Research: sources/linux/tools/rcu/rcu-cbs.py

## Purpose
This drgn script reports the total number of RCU callbacks currently in flight across possible CPUs. It supports both modern single-flavor RCU data and older kernels with separate `rcu_preempt_data` or `rcu_sched_data`.

## Important APIs/Data Structures
`get_rdp0(prog)` resolves the base per-CPU RCU data symbol, trying `rcu_preempt_data`, then `rcu_sched_data`, then `rcu_data`. The main loop uses drgn helpers `for_each_possible_cpu()` and `per_cpu_ptr()`, then reads `rdp.cblist.len`.

## Control Flow
The script resolves the per-CPU RCU data address once. It initializes `sum` to zero, iterates all possible CPUs, gets each CPU's RCU data pointer, reads the callback list length, accumulates it, and prints a single total line.

## Dependencies
It requires drgn, kernel debug/BTF information sufficient to resolve RCU symbols and fields, and privileges or access to inspect kernel memory. It imports `NULL`, `Object`, and Linux helper functions from drgn.

## Integration Points
The script is intended to be invoked as `sudo drgn rcu-cbs.py`. It integrates with the kernel's `kernel/rcu/tree.c` symbols and can be used alongside RCU stall or callback backlog debugging.

## Risks
Kernel symbol or structure changes can break lookups. The script assumes the selected RCU data structure has `cblist.len`; if that field changes, an exception will abort execution. It sums possible CPUs, not only online CPUs, which is useful for per-CPU storage but may surprise users expecting online-only accounting.

## Test/Build Signals
There is no build step. Success prints `Number of RCU callbacks in flight: N`. Lookup failures, missing debug data, or memory access faults are the main runtime failure signals.
