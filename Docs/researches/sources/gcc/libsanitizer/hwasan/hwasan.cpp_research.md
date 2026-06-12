# Research: sources/gcc/libsanitizer/hwasan/hwasan.cpp

## Purpose
`hwasan.cpp` is the core HWASan runtime entry point. It owns global process initialization, flag parsing, platform/runtime startup sequencing, global-variable tagging, exported load/store checking entry points, and process-exit reporting.

## Important APIs/Data Structures
Key global state includes `hwasan_flags`, `hwasan_inited`, `hwasan_instrumentation_inited`, `hwasan_init_is_running`, `hwasan_report_count`, and the shadow range globals. Important exported APIs are `__hwasan_init`, `__hwasan_init_static`, `__hwasan_library_loaded`, `__hwasan_library_unloaded`, `__hwasan_test_shadow`, `__hwasan_print_shadow`, and the full family of `__hwasan_load*` / `__hwasan_store*` entry points declared in `hwasan_interface_internal.h`.

## Control Flow
Initialization starts in constructor `__hwasan_init()`: cache binary name, parse HWASan/common/LSan/UBSan flags, perform platform-early setup, initialize shadow and threads via `InitInstrumentation`, tag globals, install interceptors and signal handlers, initialize TSD and allocator support, and optionally enable leak checking. Static binaries take the alternate `__hwasan_init_static()` path, which initializes shadow/GOT and walks the main ELF headers directly. After startup, compiler-emitted access hooks funnel into templated `CheckAddress` or `CheckAddressSized` from `hwasan_checks.h`. Module load/unload hooks retag globals or clear loadable segments.

## Dependencies
This file depends on `hwasan_checks.h`, `hwasan_dynamic_shadow.h`, `hwasan_globals.h`, `hwasan_poisoning.h`, thread support, reporting, `sanitizer_common` flag/symbolizer/stack components, and optional LSan/UBSan integration.

## Integration Points
It is the central join point for the whole runtime: platform files provide `InitializeOsSupport`, `InitShadow`, `InitThreads`, and signal behavior; allocator code plugs in through `HwasanAllocatorInit`; compiler instrumentation calls the exported load/store/tagging functions; loader hooks call `__hwasan_library_loaded` and `__hwasan_library_unloaded`.

## Risks
Initialization ordering is the main risk. Many comments explicitly note that some code must not touch libc too early, and `ENSURE_HWASAN_INITED` guards against instrumentation before startup completion. Any mismatch between global tagging, thread setup, and shadow mapping would produce crashes or false positives very early in process life.

## Test/Build Signals
The file contains its own signals: verbose init message, fatal shadow-mapping failure path, exit-code handling in `HwasanAtExit`, and feature-conditional branches for LSan/UBSan. The sheer number of exported symbols also makes this file a primary ABI/build completeness signal for `libhwasan`.
