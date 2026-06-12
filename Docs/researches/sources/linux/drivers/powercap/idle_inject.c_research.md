# Research: sources/linux/drivers/powercap/idle_inject.c

## Purpose
This framework forces selected CPUs into precise idle periods for power capping. Clients register a CPU mask, set run/idle durations and optional latency, then start periodic idle injection cycles.

## Important APIs and Data Structures
- `struct idle_inject_device` stores the hrtimer, idle/run durations, latency, optional update callback, and target CPU mask.
- Per-CPU `struct idle_inject_thread` stores the smpboot kthread task and `should_run` flag.
- Exported namespace `IDLE_INJECT` functions include register/unregister, start/stop, set/get duration, and set latency.
- `idle_inject_threads` registers per-CPU smpboot kthreads named `idle_inject/%u`.

## Control Flow
Early init registers per-CPU smpboot threads. A client calls `idle_inject_register_full()` or `idle_inject_register()` with a CPU mask; the framework allocates a device, initializes its timer, and associates each CPU with the device if not already registered. `idle_inject_start()` validates durations, wakes target kthreads, and starts the hrtimer. Each timer expiration optionally calls the update callback, wakes kthreads, and forwards the timer by run+idle duration. Each kthread calls `play_idle_precise()` for the configured idle duration and latency. Stop cancels the timer, disables CPU hotplug, clears run flags across the full mask, waits for inactive tasks, and re-enables hotplug. Unregister stops injection, clears per-CPU mappings, and frees memory.

## Dependencies
The framework depends on CPU hotplug, hrtimers, kthreads, smpboot per-CPU threads, scheduler RT policy setup, `play_idle_precise()`, cpumasks, and CPU idle support via Kconfig.

## Integration Points
Clients include `linux/idle_inject.h` and use exported `IDLE_INJECT` namespace symbols. It is selected by power-capping or thermal code that needs software throttling by enforced idle time.

## Risks
The file explicitly leaves higher-level synchronization to clients, so callers must prevent races between start/stop/unregister and duration changes. Each CPU can belong to only one idle-inject device. `idle_inject_set_duration()` ignores all-zero duration updates but allows zero run duration, forcing 100 percent idle. Stop may block until an active idle period completes.

## Test and Build Signals
Build requires `CONFIG_IDLE_INJECT` and `CPU_IDLE`. Runtime tests should register overlapping and non-overlapping CPU masks, start without durations and expect `-EINVAL`, verify periodic wakeups, update callback skip behavior, stop synchronization, CPU hotplug interactions, and namespace symbol use by clients.
