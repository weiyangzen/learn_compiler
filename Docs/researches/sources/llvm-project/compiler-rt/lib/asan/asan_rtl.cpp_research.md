# Research: sources/llvm-project/compiler-rt/lib/asan/asan_rtl.cpp

## Purpose
`asan_rtl.cpp` is the main ASan runtime implementation. It defines compiler instrumentation entry points, report callbacks, initialization sequencing, shadow/allocator/thread setup, no-return stack cleanup, activation, and process-exit behavior.

## Important APIs/Data Structures
- Global interface symbols: `__asan_shadow_memory_dynamic_address`, `__asan_option_detect_stack_use_after_return`, and test hook `__asan_test_only_reported_buggy_pointer`.
- Initialization state uses `asan_inited_mutex` and atomic `asan_inited`.
- Instrumentation APIs include `__asan_load*`, `__asan_store*`, `__asan_report_*`, experimental report variants, and noabort variants.
- `force_interface_symbols()` keeps interface symbols live for instrumented dynamic libraries.
- `ApplyFlags()`, `AsanInitInternal()`, `AsanInitFromRtl()`, and `TryAsanInitFromRtl()` control runtime setup.
- Runtime interfaces include `__asan_handle_no_return()`, `__asan_extra_spill_area()`, `__asan_handle_vfork()`, `__asan_set_death_callback()`, `__asan_init()`, and `__asan_version_mismatch_check()`.

## Control Flow
Memory access callbacks compute the shadow address, inspect shadow bytes, and call `ReportGenericError()` when the access crosses poisoned memory. Initialization sets tool name and flags, handles dlopen and runtime compatibility checks, initializes platform handlers, shadow memory, interceptors, allocator, TSD, signal handlers, coverage, main thread, LSan/UBSan plugins, suppressions, and symbolizer state. `__asan_init()` activates ASan and enters this initialization path. No-return handling unpoisons alternate/default/fake stacks to avoid stale stack poisoning after nonlocal exits.

## Dependencies
The file depends on nearly every ASan subsystem in this group: allocator, fake stack, interceptors, mapping, poisoning, reporting, stack, stats, suppressions, thread support, LSan, sanitizer common flags/atomics/symbolizer/interface, and optional UBSan plugin initialization.

## Integration Points
- Compiler instrumentation targets the exported load/store/report functions.
- Platform files provide shadow placement, TSD, signal, fork, exception, and dlopen hooks called during initialization.
- Allocator and low-level allocator callbacks use `PoisonShadow()` for internal heap regions.
- Dynamic libraries rely on `force_interface_symbols()` and global interface symbols.

## Risks
- Initialization order is critical: flags and platform handlers must precede shadow/allocator/thread use, and `asan_inited` is set before main-thread creation on Linux because thread start can allocate.
- Shadow checks for fixed-size accesses rely on the ASan shadow invariant and size-specific logic; incorrect changes can create false negatives.
- `AsanDie()` guards against double death by spinning forever on repeated calls.
- Windows options may be applied more than once, so `ApplyFlags()` must remain idempotent.

## Test/Build Signals
- Tests should cover fixed-size and variable-size load/store callbacks, noabort/recover behavior, initialization through preinit, dynamic preload initialization, and `__asan_handle_no_return()`.
- Build coverage should include leak-enabled, UBSan-plugin, POSIX, Windows, dynamic ASan, and fixed/dynamic shadow configurations.
- Runtime signals include correct shadow layout printing, main thread creation, symbolizer late initialization, fork/leak hooks, and exit stats when `atexit` is enabled.
