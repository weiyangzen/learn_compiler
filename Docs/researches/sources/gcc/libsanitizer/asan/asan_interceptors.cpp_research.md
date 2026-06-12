# Research: sources/gcc/libsanitizer/asan/asan_interceptors.cpp

## Purpose
Implements the main libc and runtime interception layer for AddressSanitizer on non-Fuchsia targets. The file adapts generic interceptor templates from `sanitizer_common` to ASan semantics so intercepted calls trigger shadow checks, runtime initialization, thread bookkeeping, and leak-sanitizer coordination before delegating to the real implementation.

## Important APIs/data structures
- `SetThreadName`, `OnExit`: small runtime helpers used by interceptor macros.
- `mmap_interceptor`, `munmap_interceptor`: wrappers that adjust shadow state around virtual memory changes.
- `COMMON_INTERCEPTOR_*` macro family: binds generic common-interceptor hooks to ASan-specific operations such as `ASAN_READ_RANGE`, `ASAN_WRITE_RANGE`, `TryAsanInitFromRtl`, and `StopInitOrderChecking`.
- `DECLARE_REAL_AND_INTERCEPTOR`, `REAL(...)`, `WRAP(...)`: interception plumbing from `interception/interception.h`.
- `AsanThread`, `asanThreadArgRetval()`, `asanThreadRegistry()`: thread objects used by pthread and dispatch wrappers.

## Control flow
The file first configures a large macro surface expected by `sanitizer_common_interceptors.inc`, then includes that generated interceptor body so most libc wrappers are materialized through shared templates. Runtime entry for each wrapped function typically goes through `COMMON_INTERCEPTOR_ENTER`, which initializes ASan if needed and falls back to the real libc function if initialization cannot safely proceed. Specialized paths handle memory mapping, thread creation, context switching, non-returning control transfers (`longjmp`, unwinding, `__cxa_throw`), and string helpers. `InitializeAsanInterceptors` at the bottom is the effective registration path: it wires platform interceptors, optional versioned functions, pthread hooks, `vfork`, exception handlers, and allocator-related wrappers.

## Dependencies
- Internal ASan modules: allocator, mapping, poisoning, reporting, stack, stats, suppressions, thread.
- LeakSanitizer via `lsan_common.h` for exit status, allocation suppression, and pthread create handling.
- `sanitizer_common` interceptor include files and signal/syscall helper headers.
- POSIX libc/pthread/unwind APIs gated by platform macros.

## Integration points
- Supplies most high-level function interposition used by the ASan runtime after `__asan_init`.
- Delegates actual memory-access validation to macros from `asan_interceptors_memintrinsics.h`.
- Coordinates with `asan_linux.cpp`/`asan_mac.cpp`/`asan_posix.cpp` for platform helpers such as `HandleDlopenInit`, context-stack signing, and stack unpoisoning.
- Uses `asan_report.cpp` indirectly through range-check/report macros to emit diagnostics.

## Risks
- Initialization ordering is delicate: many wrappers must behave correctly before ASan is fully initialized, especially on Apple and during `dlopen` or allocator bootstrap.
- Versioned-symbol interception can fail silently except for verbose logging, leaving partial coverage on some libc variants.
- The swapcontext/makecontext path explicitly warns about possible false positives.
- `AsanApplyToGlobals` is not implemented on Linux-family targets here, so image-global registration depends on other platform support or stays absent.

## Test/build signals
- Heavy compile-time gating by `SANITIZER_*` and `ASAN_INTERCEPT_*` macros means build coverage depends strongly on target OS/ABI.
- Inclusion of `sanitizer_common_interceptors.inc` and `sanitizer_common_syscalls.inc` is a signal that upstream sanitizer interceptor tests exercise most of this file indirectly.
- Verbose failure messages from `ASAN_INTERCEPT_FUNC*` provide runtime evidence when interposition did not bind.
