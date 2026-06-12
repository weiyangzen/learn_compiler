# Research: sources/linux/include/linux/cpuhotplug.h

## Purpose
This header defines the CPU hotplug state machine, explicit state ordering, and registration APIs for per-state startup/teardown callbacks and multi-instance hotplug callbacks.

## Important APIs/data structures
`enum cpuhp_state` enumerates prepare, starting, online, dynamic, teardown, active, and terminal online states. Setup APIs include `cpuhp_setup_state*()`, `cpuhp_setup_state_multi()`, `cpuhp_state_add_instance*()`, `cpuhp_remove_state*()`, and `cpuhp_state_remove_instance*()`. Architecture synchronization hooks include `cpuhp_ap_sync_alive()`, `arch_cpuhp_kick_ap_alive()`, and dead CPU reporting helpers.

## Control flow
CPU online invokes startup callbacks from `CPUHP_OFFLINE + 1` to `CPUHP_ONLINE`. CPU offline invokes teardown callbacks in reverse order. Prepare callbacks run on a control CPU, starting callbacks run on the hotplugged CPU with interrupts disabled, and online callbacks run in the per-CPU hotplug thread. Dynamic ranges allow subsystems without fixed ordering constraints to allocate states.

## Dependencies
It includes Linux integer types and forward-declares `struct task_struct` for architecture bringup synchronization.

## Integration points
The state list integrates architecture timers, interrupt controllers, perf, scheduler, workqueues, RCU, cpuidle, block, networking, memory, and many subsystem hotplug callbacks.

## Risks
Ordering is the main risk: explicit enum positions encode subsystem dependencies and interrupt/preemption context. Multi-instance states require instances to be removed before the state is removed. Callers must use cpuslocked variants only when already holding the CPU hotplug read lock.

## Test/build signals
Runtime validation is CPU online/offline cycling, failed bringup/teardown paths, and subsystem callbacks in each hotplug section. Build coverage should include SMP, HOTPLUG_CPU, and architectures using AP synchronization hooks.
