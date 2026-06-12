# Research: sources/gcc/libsanitizer/include/sanitizer/tsan_interface.h

## Purpose
This header is the main public ThreadSanitizer interface. It exposes synchronization annotations, mutex modeling hooks, external race-detection hooks, fiber lifecycle APIs, runtime callbacks, option providers, and report-introspection functions.

## Important APIs/data structures
- Happens-before primitives: `__tsan_acquire()` and `__tsan_release()`.
- Mutex annotation API: `__tsan_mutex_create/destroy/pre_lock/post_lock/pre_unlock/post_unlock/pre_signal/post_signal/pre_divert/post_divert`.
- Mutex flags are encoded as `static const unsigned` bitmasks such as `__tsan_mutex_read_lock`, `__tsan_mutex_try_lock`, `__tsan_mutex_recursive_lock`, and storage-duration flags.
- External race API: `__tsan_external_register_tag`, `__tsan_external_register_header`, `__tsan_external_assign_tag`, `__tsan_external_read`, `__tsan_external_write`.
- Fiber API: `__tsan_get_current_fiber`, `__tsan_create_fiber`, `__tsan_destroy_fiber`, `__tsan_switch_to_fiber`, `__tsan_set_fiber_name`.
- Runtime hooks and defaults: `__tsan_on_initialize`, `__tsan_on_finalize`, `__tsan_flush_memory`, `__tsan_default_options`, `__tsan_default_suppressions`.
- Report-query API: `__tsan_get_current_report` plus getters for report metadata, stacks, memory ops, locations, mutexes, threads, and unique thread IDs.

## Control flow
This header models several flows. Custom synchronization code emits acquire/release or mutex pre/post annotations around actual lock activity. Non-instrumented libraries can register tags, annotate object accesses, and optionally assign tags to heap objects. Fiber schedulers create fiber contexts, switch into them, and later destroy them. Report consumers first call `__tsan_get_current_report()` and then walk report arrays with the typed getter APIs.

## Dependencies
It depends on `sanitizer/common_interface_defs.h` and fixed-width integer support for `uint64_t`. The ABI assumes a matching runtime that understands the flag bitmasks and the opaque `report` pointer contract.

## Integration points
This header sits at the boundary between compiler instrumentation, user-written synchronization abstractions, coroutine/fiber runtimes, non-instrumented third-party libraries, and custom report consumers. It is one of the strongest cross-cutting integration surfaces in the listed subset.

## Risks
Incorrect annotations can hide races or create misleading reports because the header explicitly trades some checking of mutex internals for better modeling of higher-level synchronization. The report getter API is also index-based and opaque, so consumers must honor counts returned by `__tsan_get_report_data()` to avoid invalid traversal assumptions.

## Test/build signals
The file is heavily documented and organized as a stable public ABI. In the listed subset there is no direct runtime test for these entry points, so signal comes from the careful flag definitions, C linkage, and explicit report-schema documentation.
