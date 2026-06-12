# Research: sources/linux/include/linux/smpboot.h

## Purpose
This header defines the per-CPU SMP hotplug thread registration interface. It lets subsystems describe kernel threads that are created, parked, unparked, cleaned up, and run according to CPU online/offline state.

## Important APIs/Data Structures
The central structure is `struct smp_hotplug_thread`, with per-CPU task storage, list linkage, `thread_should_run()`, `thread_fn()`, lifecycle callbacks (`create`, `setup`, `cleanup`, `park`, `unpark`), `selfparking`, and `thread_comm`. The exported APIs are `smpboot_register_percpu_thread()` and `smpboot_unregister_percpu_thread()`.

## Control Flow
A subsystem fills a `struct smp_hotplug_thread` and registers it. SMP boot/hotplug infrastructure creates per-CPU threads, calls setup when a thread becomes operational, repeatedly checks `thread_should_run()` with preemption disabled, invokes `thread_fn()` when work is needed, parks threads on CPU offline, unparks them on CPU online, and runs cleanup during teardown or module exit.

## Dependencies
It depends on Linux basic types, `struct task_struct`, per-CPU task pointer storage, and the SMP boot/hotplug core that owns the thread list and lifecycle state machine.

## Integration Points
Kernel subsystems with per-CPU service threads use this interface instead of hand-rolling CPU hotplug management. The registration functions connect subsystem descriptors into the generic SMP boot/hotplug thread manager.

## Risks
Callbacks run in specific hotplug/thread contexts, so sleeping, locking, and preemption assumptions must match the callback contract. The per-CPU `store` must remain valid while registered, and unregister must coordinate with parked/running threads to avoid use-after-free. `thread_should_run()` is called with preemption disabled and must stay lightweight.

## Test/Build Signals
Build subsystems that register smpboot hotplug threads and CPU hotplug support. Runtime signals include successful CPU online/offline cycles, thread creation/parking/unparking logs, clean unregister on module exit, and absence of hung per-CPU thread or hotplug lock warnings.
