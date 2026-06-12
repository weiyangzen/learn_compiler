# Research: sources/llvm-project/compiler-rt/include/sanitizer/tsan_interface.h

## Purpose

`tsan_interface.h` declares ThreadSanitizer's public annotation, callback, fiber, and report-inspection APIs.

## Important APIs/Data Structures

Key APIs include `__tsan_acquire()`, `__tsan_release()`, mutex annotations from `__tsan_mutex_create()` through divert/signal hooks, external object tagging APIs, fiber APIs, lifecycle callbacks `__tsan_on_initialize()` and `__tsan_on_finalize()`, option/suppression hooks, `__tsan_flush_memory()`, and report query functions such as `__tsan_get_report_data()`, `__tsan_get_report_mop()`, and `__tsan_get_current_report()`. Important constants define mutex creation and operation flags, plus `__tsan_switch_to_fiber_no_sync`.

## Control Flow

Custom synchronization code creates or annotates mutexes, marks pre/post lock and unlock boundaries, and uses acquire/release annotations to add happens-before edges. Libraries can register external tags and report logical reads/writes on opaque objects. Fiber users create, switch, name, and destroy TSan fiber contexts. During report handling, clients obtain the current opaque report pointer and query stack, memory operation, location, mutex, and thread arrays by index.

## Dependencies

The header depends on `sanitizer/common_interface_defs.h` for ABI attributes and integer types such as `uint64_t`.

## Integration Points

This is the boundary between TSan instrumentation/runtime and user code that implements custom synchronization, fibers, external race-aware libraries, default configuration, suppressions, and report post-processing.

## Risks

Mutex annotation flag combinations must match the actual lock implementation or TSan can miss races or report false mutex misuse. Fiber switching must happen at the real context-switch boundary. Report pointers are opaque and only valid while TSan is reporting on the current thread.

## Test/Build Signals

Build signals include C and C++ source inclusion and symbol availability in TSan runtimes. Runtime signals include custom mutexes appearing in reports, fiber switches not creating false thread races, external tags naming logical objects, lifecycle callbacks firing, and report query functions returning expected counts and traces.
