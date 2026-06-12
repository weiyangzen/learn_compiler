# Research: sources/linux/kernel/smpboot.c

## Purpose
`smpboot.c` provides common SMP CPU bringup and teardown helpers. It creates and reuses per-CPU idle threads when `CONFIG_GENERIC_SMP_IDLE_THREAD` is enabled, and it manages registered per-CPU hotplug kthreads through a shared `smpboot_thread_fn()` loop.

## Important APIs/data structures
- `idle_thread_get()`, `idle_thread_set_boot_cpu()`, and `idle_threads_init()` manage `DEFINE_PER_CPU(struct task_struct *, idle_threads)`.
- `struct smpboot_thread_data` binds a hotplug thread to its CPU, current status, and `struct smp_hotplug_thread` descriptor.
- `smpboot_create_threads()`, `smpboot_park_threads()`, and `smpboot_unpark_threads()` walk the global `hotplug_threads` list under `smpboot_threads_lock`.
- `smpboot_register_percpu_thread()` and `smpboot_unregister_percpu_thread()` are exported registration APIs for subsystems such as softirq and stop-machine.

## Control flow
Idle initialization stores the boot CPU's current task, then forks idle tasks for other possible CPUs. Hotplug registration creates parked kthreads on every possible CPU, stores task pointers in the descriptor's per-CPU `store`, and calls optional `create` callbacks after the task reaches `TASK_PARKED`. The common thread loop responds to stop, park, first setup, unpark, and normal run states; it calls descriptor callbacks in that order and sleeps when `thread_should_run()` is false.

## Dependencies
The file depends on CPU masks, kthreads, percpu storage, hotplug state, scheduling, and slab allocation. It consumes public `linux/smpboot.h` descriptors and private declarations from `kernel/smpboot.h`.

## Integration points
Subsystems register a `struct smp_hotplug_thread` to receive one kthread per CPU. CPU hotplug code calls create, park, and unpark helpers. Stop-machine registers migration stopper threads, and softirq registers `ksoftirqd` through this facility.

## Risks
The code assumes each hotplug thread runs on its assigned CPU and uses `BUG_ON()` when that invariant is broken. Callback ordering matters: `cleanup` must mirror `setup`, and `park` is only called for active threads. Allocation or kthread creation failure aborts registration and destroys already created threads for that descriptor.

## Test/build signals
Build coverage comes from `CONFIG_SMP`, `CONFIG_GENERIC_SMP_IDLE_THREAD`, and users that register percpu hotplug threads. Runtime signals include failed `fork_idle()` errors, `WARN_ON()` if parked tasks do not become inactive before `create`, and boot failures if core registrations use `BUG_ON()` around this API.
