# Research: sources/linux/mm/kfence/Makefile

## Purpose
The KFENCE Makefile defines the objects and compile flags for the Kernel Electric-Fence memory safety detector under `mm/kfence`. It always builds core runtime/reporting objects when the directory is selected and conditionally adds the KUnit test object.

## Important APIs and Data Structures
- `CONTEXT_ANALYSIS := y` enables context-analysis metadata for this directory.
- `obj-y := core.o report.o` builds the KFENCE allocator/fault runtime and report generator into the kernel when KFENCE is configured.
- `obj-$(CONFIG_KFENCE_KUNIT_TEST) += kfence_test.o` adds the test suite only for the KUnit test configuration.
- `CFLAGS_kfence_test.o := -fno-omit-frame-pointer -fno-optimize-sibling-calls` preserves stack traces for report-matching tests.

## Control Flow
Kbuild evaluates this Makefile during the `mm/kfence` build. Runtime code is compiled from `core.c` and `report.c`; when `CONFIG_KFENCE_KUNIT_TEST=y` or module-compatible test settings include it, `kfence_test.c` is compiled with special frame-preserving flags so stack trace output remains predictable.

## Dependencies
The file depends on Kbuild's `obj-y`, `obj-$()`, and per-object `CFLAGS_*.o` mechanisms, plus configuration symbols selecting KFENCE and its KUnit tests.

## Integration Points
- `core.o` provides allocation, free, initialization, debugfs, and page-fault handling.
- `report.o` provides diagnostic formatting and fault policy handling.
- `kfence_test.o` integrates with KUnit and console tracepoints to validate report output.

## Risks
- Removing frame-pointer/sibling-call flags for `kfence_test.o` can make tests fail because expected report functions may disappear or shift in stack traces.
- If `core.o` and `report.o` are separated incorrectly, exported internal declarations in `kfence.h` will fail to link.
- `CONTEXT_ANALYSIS` may affect static analysis expectations for guarded-by annotations in KFENCE sources.

## Test/Build Signals
- Build with normal KFENCE enabled should compile `core.o` and `report.o`.
- Build with `CONFIG_KFENCE_KUNIT_TEST` should include `kfence_test.o` and preserve stack frames.
- KUnit report-matching tests are the main signal that these compile flags are still suitable.
