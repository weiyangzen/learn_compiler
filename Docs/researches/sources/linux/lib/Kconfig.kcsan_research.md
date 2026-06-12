# Research: sources/linux/lib/Kconfig.kcsan

## Purpose
This file defines Kernel Concurrency Sanitizer configuration. KCSAN is a compile-instrumented, sampling-based data-race detector that uses watchpoints and optional stricter memory-model checks.

## Important APIs and data structures
The primary symbols are `HAVE_ARCH_KCSAN`, `HAVE_KCSAN_COMPILER`, and menuconfig `KCSAN`. Runtime and reporting controls include `KCSAN_VERBOSE`, `KCSAN_SELFTEST`, `KCSAN_EARLY_ENABLE`, `KCSAN_NUM_WATCHPOINTS`, delay and randomization settings, `KCSAN_REPORT_ONCE_IN_MS`, `KCSAN_STRICT`, `KCSAN_WEAK_MEMORY`, `KCSAN_REPORT_VALUE_CHANGE_ONLY`, `KCSAN_ASSUME_PLAIN_WRITES_ATOMIC`, `KCSAN_IGNORE_ATOMICS`, and `KCSAN_PERMISSIVE`. Test symbols include `KCSAN_KUNIT_TEST`.

## Control flow
Kconfig exposes KCSAN only if the architecture and compiler support ThreadSanitizer-style kernel instrumentation. Enabling KCSAN selects constructors and stacktrace support, then exposes knobs controlling sampling frequency, watchpoint delays, reporting filters, strictness, weak-memory modeling, and tests.

## Dependencies
KCSAN depends on `DEBUG_KERNEL`, architecture support, compiler support for `-fsanitize=thread` plus kernel parameters, and it excludes `KASAN`. Its KUnit test requires tracepoints and KUnit and selects torture-test infrastructure.

## Integration points
This file is sourced by `Kconfig.debug` under generic debugging instruments. Its symbols affect compiler instrumentation and runtime behavior under `kernel/kcsan/`, and `lib/Makefile` uses sanitizer exclusion variables such as `KCSAN_SANITIZE_ubsan.o := n` for runtime code that must not be instrumented.

## Risks
KCSAN is sampling-based, so configuration can trade false negatives for overhead. Strict and weak-memory modes can increase reports and instrumentation cost. Verbose reporting calls into more subsystems during report generation, which may risk recursion or deadlocks. KCSAN is mutually exclusive with KASAN in this configuration.

## Test/build signals
Build signals include successful compiler capability checks and instrumented builds with `CONFIG_KCSAN=y`. Runtime signals include boot selftests when `KCSAN_SELFTEST=y`, debugfs controls if available, rate-limited race reports, and passing `KCSAN_KUNIT_TEST` when configured.
