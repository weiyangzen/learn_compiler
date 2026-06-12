# Research: sources/linux/kernel/padata.c

## Purpose
`padata.c` implements the generic parallel-data framework. It lets callers run per-object parallel callbacks on a CPU mask while preserving serialized callback order, and it also provides an early-boot multithreaded job helper.

## Important APIs/Data Structures
- `struct padata_instance` owns workqueues, CPU masks, flags, sysfs state, hotplug state, and a shell list.
- `struct padata_shell` points to current `struct parallel_data` under RCU.
- `struct parallel_data` contains sequence state, per-CPU reorder lists, serial queues, masks, and a refcount.
- `struct padata_priv` is caller-owned work with `parallel` and `serial` callbacks.
- Public APIs include `padata_do_parallel()`, `padata_do_serial()`, `padata_set_cpumask()`, `padata_alloc()`, `padata_free()`, `padata_alloc_shell()`, `padata_free_shell()`, `padata_do_multithreaded()`, and `padata_init()`.
- Sysfs attributes `serial_cpumask` and `parallel_cpumask` expose mask tuning.

## Control Flow
`padata_do_parallel()` validates instance state and callback CPU, assigns a sequence number, takes a `parallel_data` reference, and queues a parallel worker or runs the callback inline when the global work pool is exhausted. The caller must later call `padata_do_serial()`, which places completed work into a hashed per-CPU reorder list unless it is the next sequence. `padata_reorder()` advances sequence order, queues serial callbacks on the requested callback CPU, and keeps pulling any now-ready reorder entries. Serial workers drain local serial lists, invoke caller serial callbacks with bottom halves disabled, and release the matching `parallel_data` references. CPU-mask updates and CPU hotplug replace all shells' `parallel_data` under RCU, stop invalid instances, and free old data after readers drain. `padata_do_multithreaded()` divides an init-time job into aligned chunks and coordinates helper work items plus the current task through a completion.

## Dependencies
- Workqueue, CPU hotplug, cpumask, RCU, refcount, percpu allocation, sysfs, and kobject infrastructure.
- `linux/padata.h` defines public structures, flags, and callback contracts.
- CPU online/possible masks drive workqueue affinity and validation.
- `system_dfl_wq` is used for init-time multithreaded jobs.

## Integration Points
- Crypto and other high-throughput subsystems can use padata to parallelize streams while preserving output order.
- Sysfs entries let administrators tune serial and parallel CPU masks for an instance.
- CPU hotplug callbacks keep active padata instances consistent with online CPUs.
- Early init code can use `padata_do_multithreaded()` before normal runtime consumers allocate instances.

## Risks
- Every successful `padata_do_parallel()` must be paired with `padata_do_serial()` or `parallel_data` references and ordering state leak.
- Reordering depends on sequence wrap handling and correct per-CPU list locking.
- Mask changes set `PADATA_RESET`; callers see `-EBUSY` while replacement is in progress.
- This source contains duplicated `return 0;`, duplicated `INIT_WORK()`, and a duplicated macro body line in the shown subset; these should be treated as build/review signals.

## Test/Build Signals
- Build should cover `CONFIG_HOTPLUG_CPU` and non-hotplug configurations.
- Runtime tests should verify ordered serial callbacks despite out-of-order parallel completion, callback CPU fallback, mask sysfs parsing, CPU offline replacement, and exhausted work-item inline execution.
- Init-time tests should exercise single-thread and multi-thread `padata_do_multithreaded()` paths, including chunk alignment and NUMA-aware queuing.
