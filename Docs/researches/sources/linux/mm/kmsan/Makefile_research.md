# Research: sources/linux/mm/kmsan/Makefile

## Purpose

This Makefile defines how the KernelMemorySanitizer runtime is built. It compiles the KMSAN runtime objects into `mm/kmsan/`, disables instrumentation that would recurse into the sanitizer itself, and conditionally includes the KUnit test module.

## Important APIs/Data Structures

- `obj-y := core.o instrumentation.o init.o hooks.o report.o shadow.o` makes the runtime components built-in when KMSAN is enabled by the parent build.
- `KMSAN_SANITIZE := n`, `KCOV_INSTRUMENT := n`, and `UBSAN_SANITIZE := n` disable sanitizer/coverage instrumentation for this directory.
- `CC_FLAGS_KMSAN_RUNTIME` centralizes runtime-safe compiler flags: no stack protector, optional no conserve-stack, and disabled branch profiling.
- `CFLAGS_REMOVE_*.o = $(CC_FLAGS_FTRACE)` removes ftrace instrumentation from each runtime object.
- `obj-$(CONFIG_KMSAN_KUNIT_TEST) += kmsan_test.o` enables the test file only under its config symbol.
- `KMSAN_SANITIZE_kmsan_test.o := y` intentionally instruments the tests so they exercise real compiler hooks.

## Control Flow

The build first collects the core runtime objects into `obj-y`. Directory-wide sanitizer and coverage toggles prevent recursive runtime instrumentation. Then each runtime object receives the same runtime compiler flags and has ftrace flags removed. If `CONFIG_KMSAN_KUNIT_TEST` is set, `kmsan_test.o` is added with KMSAN instrumentation enabled and the uninitialized-variable warning suppressed, because many tests intentionally create uninitialized values.

## Dependencies

The Makefile depends on Kbuild variables such as `obj-y`, `obj-$()`, `CFLAGS_REMOVE_*`, `KMSAN_SANITIZE_*`, `KCOV_INSTRUMENT`, `UBSAN_SANITIZE`, `CC_FLAGS_FTRACE`, `cc-option`, and `cc-disable-warning`. It assumes the surrounding kernel Kbuild enables this directory only for a KMSAN-capable configuration.

## Integration Points

It ties together `core.c`, `instrumentation.c`, `init.c`, `hooks.c`, `report.c`, and `shadow.c` as a non-instrumented runtime library. It also creates the contrast needed for `kmsan_test.c`: tests are instrumented while the runtime is not, matching normal kernel code calling into sanitizer hooks.

## Risks

Accidentally enabling KMSAN, ftrace, KCOV, UBSAN, stack protector, or branch profiling on runtime objects can cause recursion, invalid metadata accesses, or early boot crashes. Accidentally disabling KMSAN instrumentation for `kmsan_test.o` would make many tests meaningless. Adding new runtime source files requires matching `CFLAGS_REMOVE_*` and `CFLAGS_*` entries.

## Test/Build Signals

The key build signal is that all six runtime objects build without sanitizer recursion and `kmsan_test.o` appears only when `CONFIG_KMSAN_KUNIT_TEST=y/m`. The `cc-disable-warning, uninitialized` flag should suppress intentional test warnings. Runtime validation comes indirectly from the KMSAN KUnit suite and from booting a KMSAN kernel without recursive instrumentation failures.
