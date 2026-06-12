# Research: sources/linux/kernel/gcov/base.c

## Purpose
`base.c` maintains common gcov profiling state: it gates gcov event delivery, replays already registered coverage entries when events become enabled, serializes gcov numeric values into gcov format, and removes module-owned coverage entries during module unload.

## Important APIs/Data Structures
- `gcov_events_enabled` records whether `gcov_event()` callbacks should be emitted.
- `DEFINE_MUTEX(gcov_lock)` serializes gcov list and event operations.
- Public helpers are `gcov_enable_events()`, `store_gcov_u32()`, and `store_gcov_u64()`.
- With `CONFIG_MODULES`, `gcov_module_notifier()` and `gcov_nb` handle module unload cleanup.

## Control Flow
`gcov_enable_events()` takes `gcov_lock`, enables event delivery, iterates all registered `gcov_info` entries with `gcov_info_next()`, emits `GCOV_ADD` for each, periodically reschedules, and releases the mutex. The store helpers optionally write little machine-endian gcov words into a caller-provided buffer and always return the byte count that would be stored.

When modules are enabled, `gcov_init()` registers a module notifier at `device_initcall` time. On `MODULE_STATE_GOING`, `gcov_module_notifier()` locks gcov state, walks the registered info list, unlinks entries whose coverage data belongs to the unloading module, and emits `GCOV_REMOVE` if events are enabled.

## Dependencies
This file depends on the internal `gcov.h` API for `struct gcov_info`, list iteration, unlinking, module membership checks, and event callbacks. It also depends on module notifiers, mutexes, scheduler rescheduling, and initcall infrastructure.

## Integration Points
- Compiler-specific gcov code registers `gcov_info` entries consumed by this file.
- Debugfs gcov code calls `gcov_enable_events()` once it can handle callbacks.
- Module unload integrates through the kernel module notifier chain.
- Serialization helpers are shared by code that emits `.gcda`-compatible data.

## Risks
- Event replay must happen under `gcov_lock` so entries are not concurrently removed.
- Module unload cleanup must unlink before module memory disappears; missing a matching entry could leave stale pointers.
- `store_gcov_u32()` and `store_gcov_u64()` use raw pointer arithmetic on `void *`; callers must provide correctly sized and aligned buffers.

## Test/Build Signals
- Build signals include `CONFIG_GCOV_KERNEL` with and without `CONFIG_MODULES`, plus GCC and Clang gcov backends.
- Runtime signals include debugfs coverage events appearing after `gcov_enable_events()`, correct `.gcda` numeric encoding, and clean add/remove events across module load/unload.
