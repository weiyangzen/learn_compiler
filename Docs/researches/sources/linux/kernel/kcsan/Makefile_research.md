# Research: sources/linux/kernel/kcsan/Makefile

## Purpose
`kcsan/Makefile` defines how the Kernel Concurrency Sanitizer runtime, debugfs interface, reporting path, boot selftest, and KUnit test are built and instrumented.

## Important APIs/Data Structures
- `obj-y := core.o debugfs.o report.o` always builds the main KCSAN runtime objects when this directory is selected.
- `obj-$(CONFIG_KCSAN_SELFTEST) += selftest.o` adds boot selftests.
- `obj-$(CONFIG_KCSAN_KUNIT_TEST) += kcsan_test.o` adds the KUnit suite.
- `KCSAN_SANITIZE := n`, `KCOV_INSTRUMENT := n`, and `UBSAN_SANITIZE := n` prevent recursive sanitizer instrumentation of the sanitizer runtime.
- `CFLAGS_REMOVE_* = $(CC_FLAGS_FTRACE)` removes ftrace instrumentation from critical objects.
- `KCSAN_INSTRUMENT_BARRIERS_selftest.o := y` enables barrier instrumentation specifically for selftest coverage.

## Control Flow
The file has build-time control flow through Kbuild variables. Core objects are built unconditionally for the selected KCSAN directory, while selftest and KUnit objects are gated by config symbols. Per-object CFLAGS tune instrumentation and stack options for runtime safety.

## Dependencies
- Kbuild object selection, sanitizer control variables, compiler option probing, and ftrace flag removal.
- `CONFIG_KCSAN_SELFTEST` and `CONFIG_KCSAN_KUNIT_TEST` determine optional test coverage.
- `$(CFLAGS_KCSAN)` and `$(DISABLE_STRUCTLEAK_PLUGIN)` are supplied by broader kernel build logic.

## Integration Points
- Coordinates with `core.c`, `debugfs.c`, `report.c`, `selftest.c`, and `kcsan_test.c`.
- Prevents KCSAN/KCOV/UBSAN/ftrace recursion in files that implement sanitizer callbacks and reporting.
- Enables frame pointers for `kcsan_test.o` so stack-based report matching is more reliable.

## Risks
- Accidentally instrumenting KCSAN runtime objects can cause recursion, false reports, or crashes.
- Removing ftrace and stack protector flags changes debug/protection coverage for these objects but is needed for sanitizer runtime constraints.
- Test objects are config-gated; missing config options can hide regressions in barrier or report behavior.

## Test/Build Signals
- Successful KCSAN builds should include `core.o`, `debugfs.o`, and `report.o`.
- `CONFIG_KCSAN_SELFTEST=y` should compile and run `selftest.o`.
- `CONFIG_KCSAN_KUNIT_TEST=y` should compile `kcsan_test.o` with KCSAN instrumentation flags and KUnit registration.
