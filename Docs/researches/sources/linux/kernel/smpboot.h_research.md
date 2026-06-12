# Research: sources/linux/kernel/smpboot.h

## Purpose
This private kernel header declares SMP boot helpers used inside `kernel/`. It separates local CPU-hotplug thread plumbing from the wider public `linux/smpboot.h` descriptor definitions.

## Important APIs/data structures
- `idle_thread_get()`, `idle_thread_set_boot_cpu()`, and `idle_threads_init()` are declared when `CONFIG_GENERIC_SMP_IDLE_THREAD` is enabled.
- Inline no-op or `NULL` fallbacks are provided when generic idle threads are disabled.
- `smpboot_create_threads()`, `smpboot_park_threads()`, and `smpboot_unpark_threads()` expose per-CPU hotplug thread lifecycle hooks.
- `cpuhp_threads_init()` is declared for CPU hotplug thread initialization.

## Control flow
The header itself has no runtime flow, but it selects between real idle-thread declarations and inline stubs at compile time. Callers can invoke idle helpers unconditionally while the configuration decides whether they do work.

## Dependencies
It forward-declares `struct task_struct` and relies on `CONFIG_GENERIC_SMP_IDLE_THREAD` and `__init` definitions from surrounding include context. Implementations live in `smpboot.c` and related CPU hotplug code.

## Integration points
`smpboot.c` includes this header for local declarations. Other kernel code can use the hotplug thread lifecycle functions without depending on implementation internals.

## Risks
The stub `idle_thread_get()` returns `NULL`, while the real implementation returns either a task pointer or an `ERR_PTR(-ENOMEM)`. Callers must be aware of configuration-dependent semantics if they directly inspect the return value.

## Test/build signals
The main signal is compile-time: configurations without generic idle threads should still build due to the inline stubs. SMP and CPU hotplug builds exercise the non-idle lifecycle prototypes.
