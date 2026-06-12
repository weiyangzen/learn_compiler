# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan.cpp

## Purpose
This file implements the core NSan runtime: public/private runtime interfaces, instrumentation callbacks, shadow memory copy/type maintenance, consistency checking, fcmp diagnostics, user check/dump helpers, stats hooks, and process initialization.

## Important APIs/Data Structures
Key exported APIs include `__nsan_copy_values`, fixed-size `__nsan_copy_4/8/16`, `__nsan_set_value_unknown`, fixed-size unknown setters, shadow pointer load/store helpers for float/double/long double, raw shadow pointer accessors, `__nsan_dump_shadow_mem`, `__nsan_internal_check_*`, `__nsan_fcmp_fail_*`, `__nsan_check_*`, `__nsan_dump_*`, `__nsan_print_accumulated_stats`, and `__nsan_init`.

Important internal structures are `Decorator`, `PrintBuffer`, `FTPrinter`, `LargestFT`, thread-local shadow return/argument buffers, and `ContinuationType`.

## Control Flow
Memory-copy helpers copy both shadow type bytes and scaled shadow values. Store helpers stamp type patterns before returning a shadow address; load helpers validate type patterns and optionally record load-tracking stats. `checkFT` compares native and shadow values, applies NaN checks, absolute and relative thresholds, suppressions, stats collection, warning formatting, halt behavior, and resume policy. `fCmpFailFT` reports precision-dependent comparison divergence unless suppressed or disabled.

`__nsan_init` guards against re-entry, initializes flags/suppressions/platform mappings, reserves shadow/type memory, installs interceptors, initializes TSD and allocator state, creates the main thread object, initializes stats, optionally registers exit stats, and marks the runtime initialized.

## Dependencies
The file depends on NSan flags, stats, suppressions, thread management, platform mapping, sanitizer atomic/common/libc/report/symbolizer/stacktrace support, and C math/stdio/stdlib headers.

## Integration Points
Compiler instrumentation emits calls into the exported shadow pointer, check, dump, and fcmp functions. Interceptors call the copy/unknown helpers. The allocator and thread runtime rely on initialization sequencing from `__nsan_init`.

## Risks
Initialization order is delicate because interceptors may run before the runtime is fully initialized. Type-pattern validation must stay synchronized with instrumentation. Diagnostic paths call symbolization and printing, so interceptor recursion is a concern. Threshold arithmetic, `__float128` formatting truncation, and `long double` handling can affect warning quality.

## Test/Build Signals
Build signals include successful linkage of all exported instrumentation symbols. Unit coverage comes from NSan ULP tests and integration tests that compile with `-fsanitize=numerical`; runtime validation would include warning behavior, fcmp mismatch reporting, and clean initialization under intercepted libc calls.
