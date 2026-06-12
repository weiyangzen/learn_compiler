# Research: sources/linux/tools/workqueue/wq_dump.py

## Purpose
drgn script that dumps current Linux workqueue topology, affinity scopes, worker pools, and per-workqueue pool mappings.

## Important APIs/data structures
Uses helpers such as `cpumask_str()`, `wq_type_str()`, and `print_pod_type()` plus drgn list/percpu/cpumask/idr iterators.

Observed top-level signals: `def err(s):`, `def cpumask_str(cpumask):`, `def wq_type_str(wq):`, `def print_pod_type(pt):`, `import sys`, `import drgn`, `from drgn.helpers.linux.list import list_for_each_entry,list_empty`, `from drgn.helpers.linux.percpu import per_cpu_ptr`, `from drgn.helpers.linux.cpumask import for_each_cpu,for_each_possible_cpu`.

## Control flow
At startup it reads global workqueue symbols from the live/debug target, prints affinity scope details, enumerates worker pools, then prints workqueue-to-pool mapping by CPU.

## Dependencies
Requires drgn, Linux kernel debug symbols, and workqueue globals/constants available in the target kernel.

## Integration points
Used as an operations/debugging aid for kernel workqueue internals.

## Risks
Symbol names and structure fields must match the running kernel; output is a snapshot and may race with live changes.

## Test/build signals
Run with drgn against a kernel and verify all sections print without lookup exceptions.
