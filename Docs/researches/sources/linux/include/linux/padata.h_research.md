# Research: sources/linux/include/linux/padata.h

## Purpose
Declares the padata parallel execution framework for splitting work across CPUs while preserving serial completion order when needed.

## Important APIs/data structures
Key types include `struct padata_priv`, `struct padata_shell`, `struct padata_instance`, `struct padata_mt_job`, `struct padata_work`, and CPU mask/state fields. APIs include `padata_alloc`, `padata_free`, `padata_do_parallel`, `padata_do_serial`, `padata_do_multithreaded`, CPU mask update/start/stop helpers, and work initialization.

## Control flow
A user allocates an instance, submits parallel jobs with callbacks and sequence metadata, workers run on allowed parallel CPUs, completions are reordered through the serial path, and multithreaded jobs divide a numeric range across chunks.

## Dependencies
Depends on workqueues, cpumasks, spinlocks, lists, refcounts, completions, and CPU hotplug/state management.

## Integration points
Integrates crypto, networking, and bulk kernel jobs that need CPU-parallel execution with ordered completion or range chunking.

## Risks
Callbacks must obey padata lifetime rules and cannot free state before serial completion. CPU mask updates and hotplug races can strand work if synchronization is wrong.

## Test/build signals
Build signals are users compiling with padata prototypes. Runtime signals include parallel callback execution, ordered serial callbacks, correct multithreaded range coverage, and clean start/stop behavior.
