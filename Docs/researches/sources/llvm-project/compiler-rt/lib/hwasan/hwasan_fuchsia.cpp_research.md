# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_fuchsia.cpp

## Purpose
This file implements Fuchsia-specific HWASan support. It initializes shadow bounds, manages thread lifecycle through sanitizer hooks, performs platform tag-ABI checks, fills shadow via Fuchsia runtime helpers, and provides no-op substitutes for Linux-only facilities.

## Important APIs/Data Structures
Important symbols include TLS `__hwasan_tls`, `EarlySanitizerInit`, `InitShadow`, `InitThreads`, `GetCurrentThreadLongPtr`, `Thread::InitState`, thread hook helpers, `TagMemoryAligned`, and exported `__sanitizer_*_thread_*_hook` plus `__sanitizer_module_loaded`.

## Control Flow
Early sanitizer initialization calls `__hwasan_init`. Shadow bounds come from `__sanitizer::InitShadowBounds`. `InitThreads` reserves aligned thread-list storage, creates the main thread, and initializes its stack ring buffer. Thread creation hooks create a HWASan thread object before thread start, finish initialization in the new thread, and release it on abort or exit.

## Dependencies
The file depends on Fuchsia sanitizer support, Zircon features/syscalls, HWASan runtime headers, report/thread/thread-list internals, and Fuchsia-provided startup/thread/module hooks.

## Integration Points
It replaces Linux signal/interceptor/TSD/atexit mechanisms with Fuchsia hooks. `__sanitizer_module_loaded` connects dynamic module loading to HWASan global registration.

## Risks
Thread initialization is split across parent and child hooks; incorrect ordering can leave TLS or ring buffers unset. Address-tagging feature checks are platform-specific. Several Linux-style hooks are intentionally no-ops, so code must not assume signal-based reporting on Fuchsia.

## Test/Build Signals
Fuchsia HWASan startup, thread lifecycle, module-loaded, and tag-mismatch tests validate this file. Build success depends on Fuchsia-only headers and hook symbols.
