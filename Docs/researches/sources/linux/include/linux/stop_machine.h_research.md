# Research: sources/linux/include/linux/stop_machine.h

## Purpose
Defines the stop-machine and per-CPU stopper interfaces used to run non-sleeping callbacks while target CPUs are monopolized or the whole machine is quiesced.

## Important APIs/data structures
`cpu_stop_fn_t` is the callback signature. `struct cpu_stop_work` carries queued stopper work, with SMP and UP-specific layouts. Public entry points include `stop_one_cpu()`, `stop_two_cpus()`, `stop_one_cpu_nowait()`, `stop_machine()`, `stop_machine_cpuslocked()`, `stop_core_cpuslocked()`, `stop_machine_from_inactive_cpu()`, park/unpark helpers, and `print_stop_info()`.

## Control flow
On SMP builds, callers queue stopper work to one or more online CPUs or invoke `stop_machine()` to schedule stopper threads on CPUs and run callbacks with interrupts disabled. UP fallbacks either execute the callback locally under preemption or IRQ disabling, or schedule work for the nowait case. `stop_machine_cpuslocked()` assumes the CPU hotplug read lock is already held.

## Dependencies
Depends on CPU hotplug state, cpumasks, SMP helpers, lists, workqueues for UP nowait fallback, task state for diagnostics, preemption and local IRQ controls.

## Integration points
Used by CPU hotplug, text patching, module/core kernel transitions, and code that needs a global exclusion point stronger than ordinary locks.

## Risks
Callbacks must not sleep and must be short; stop-machine stalls the system and can deadlock if callbacks wait on work that requires stopped CPUs. CPU hotplug locking and cpumask selection must match the caller's assumptions.

## Test/build signals
Build coverage should include SMP, UP, and HOTPLUG_CPU combinations. Runtime signals include successful CPU hotplug, stop-machine users completing without lockdep stalls, and no warnings from stopper diagnostics.
