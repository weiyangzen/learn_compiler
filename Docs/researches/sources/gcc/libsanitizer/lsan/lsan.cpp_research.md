# Research: sources/gcc/libsanitizer/lsan/lsan.cpp

## Purpose
This file is the standalone LeakSanitizer runtime bootstrap. It initializes flags, common runtime support, the allocator, interception, thread tracking, signal handlers, and process-exit leak checking.

## Important APIs/data structures
- Global state: `lsan_inited` and `lsan_init_is_running` prevent recursive or repeated initialization.
- `InitializeFlags()` sets common defaults, registers LSan/common flags, parses `__lsan_default_options()` and `LSAN_OPTIONS`, and initializes reporting paths.
- `__lsan_init()` is the main initialization entry point.
- `__sanitizer::BufferedStackTrace::UnwindImpl(...)` specializes stack unwinding for LSan by pulling current thread stack bounds from thread context.
- `__sanitizer_print_stack_trace()` exposes a public stack-printing helper.
- `WordIsPoisoned()` is stubbed to `false`, reflecting standalone LSan rather than ASan-style shadow poisoning.

## Control flow
Startup flow is strict and ordered: guard against recursion, set the tool name, cache the binary name, initialize flags and platform early state, initialize common LSan, initialize the allocator, replace system malloc, install interceptors, initialize thread tracking, install signal and exit/fork hooks, initialize coverage, then mark the runtime initialized. The unwind path separately consults thread stack bounds and chooses fast or slow unwinding.

## Dependencies
It depends on `lsan.h`, `lsan_allocator.h`, `lsan_common.h`, `lsan_thread.h`, sanitizer flag/parser APIs, and sanitizer interface internals.

## Integration points
This file is the central orchestrator for the listed LSan subset. It integrates directly with allocator setup in `lsan_allocator.cpp`, runtime helper declarations in `lsan.h`, common flag handling, system malloc replacement, and interceptor initialization.

## Risks
Initialization order is the main risk. Several steps are sensitive to happening before user allocations or thread creation, especially malloc replacement and interceptor installation. The recursion guard also matters because early initialization paths often touch code that can allocate or symbolize.

## Test/build signals
The function boundaries are clean and explicit, which helps initialization-order review. Build-wise, this file is part of the installed `liblsan` source set, and its stack-trace API plus coverage initialization show it is meant to participate in both diagnostics and testing workflows.
