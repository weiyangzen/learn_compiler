# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan.cpp

## Purpose
This is the central HWAddressSanitizer runtime implementation. It owns flag initialization, process startup, shadow/instrumentation setup, compiler ABI entry points, tag-mismatch dispatch, memory-access checking wrappers, stack cleanup hooks, memory usage reporting, and global initialization.

## Important APIs/Data Structures
Important globals include `hwasan_flags`, `hwasan_inited`, `hwasan_instrumentation_inited`, `hwasan_init_is_running`, `hwasan_report_count`, shadow-range globals, and `__hwasan_shadow_memory_dynamic_address`. Exported ABI functions include `__hwasan_init`, `__hwasan_init_static`, `__hwasan_load*`, `__hwasan_store*`, `__hwasan_tag_memory`, `__hwasan_tag_pointer`, `__hwasan_test_shadow`, `__hwasan_handle_longjmp`, and `__hwasan_tag_mismatch4`.

## Control Flow
Startup enters `__hwasan_init`, initializes flags and platform support, sets callbacks, maps shadow through `InitInstrumentation`, registers already loaded globals, initializes thread state, interceptors, signal handlers, allocator, fork handlers, LSan, and UBSan. Instrumented load/store callbacks call `CheckAddress` or `CheckAddressSized`. Mismatches flow through traps or assembly stubs into `HwasanTagMismatch`, then `HandleTagMismatch`, then reporting.

## Dependencies
The file depends on HWASan checks, dynamic shadow, globals, mapping, poisoning, reporting, thread/thread-list internals, sanitizer common flags, stack depot, symbolizer, and optional UBSan/LSan integration.

## Integration Points
This file is the compiler-emitted runtime ABI surface. It also coordinates platform files (`hwasan_linux.cpp`, `hwasan_fuchsia.cpp`), allocator initialization, global descriptor handling, sanitizer common reporting, and the process lifecycle.

## Risks
Initialization ordering is high risk: interceptors, allocator, shadow, TLS, symbolizer, and Android logging have strict dependencies. Access-size encoding must match `hwasan_checks.h` and platform signal decoding. ABI functions are externally referenced by instrumented code and cannot be renamed casually.

## Test/Build Signals
Build success shows the ABI surface is defined. Runtime signals include successful HWASan initialization, mapped shadow, working load/store instrumentation callbacks, usable `__hwasan_test_shadow`, and correct fatal or recoverable reports for tag mismatches.
