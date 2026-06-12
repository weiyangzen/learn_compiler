# Research: sources/linux/kernel/stop_machine.c

## Purpose
`stop_machine.c` implements high-priority per-CPU stopper threads and the `stop_machine()` family of APIs. These APIs execute callbacks while target CPUs are monopolized, often with interrupts disabled, for operations that need a quiescent or tightly synchronized CPU set.

## Important APIs/data structures
- `struct cpu_stop_done` counts pending stopper completions and collects a return value.
- `struct cpu_stopper` is per-CPU state containing the stopper thread, lock, enabled flag, pending work list, and diagnostic caller/function fields.
- `struct multi_stop_data` coordinates multi-CPU state-machine progress.
- Public APIs include `stop_one_cpu()`, `stop_one_cpu_nowait()`, `stop_two_cpus()`, `stop_machine_cpuslocked()`, `stop_machine()`, `stop_core_cpuslocked()`, and `stop_machine_from_inactive_cpu()`.
- `print_stop_info()` reports stopper callback and caller symbols for diagnostics.

## Control flow
Work is queued to a target CPU's `cpu_stopper` under its raw spinlock; if enabled, the per-CPU stopper thread is awakened. The stopper thread removes work, increments preempt count to make callbacks atomic-like, invokes the callback, signals completion, and repeats until the queue is empty. Multi-CPU stop uses `multi_cpu_stop()` as a state machine: prepare, disable IRQs, run the active callback, and exit, with atomic acknowledgements moving all participants between states.

## Dependencies
This file depends on kthreads, per-CPU state, raw spinlocks, completions, CPU masks, CPU hotplug locking, NMI watchdog handling, RCU stall suppression, and `smpboot_register_percpu_thread()` for stopper thread creation.

## Integration points
The migration stopper threads are registered as an SMP hotplug thread named `migration/%u`. CPU hotplug calls `stop_machine_park()` and `stop_machine_unpark()`. Architecture or core kernel callers use stop-machine for text patching, CPU hotplug transitions, and other globally synchronized changes.

## Risks
Callbacks must not sleep. Queueing order is carefully serialized to avoid deadlock between `stop_two_cpus()` and multi-CPU stop. CPU offline races can return `-ENOENT` or execute partially depending on caller locking. The local source includes duplicated declaration and assignment lines around `cpu_stop_queue_two_works()` and `stopper->caller = 0`, with the duplicate declaration being a build risk.

## Test/build signals
Initialization happens through `early_initcall(cpu_stop_init)`, which registers stopper threads and unparks the boot CPU stopper. Runtime warnings detect preempt-count leakage from callbacks and non-empty work queues at park time. `CONFIG_SCHED_SMT` enables `stop_core_cpuslocked()`.
