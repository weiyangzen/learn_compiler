# Research: sources/linux/tools/testing/selftests/kcmp/Makefile

## Purpose

This Makefile builds the `kcmp_test` selftest program for the `kcmp()` syscall.

## Important APIs and Data Structures

- `CFLAGS += $(KHDR_INCLUDES)` adds in-tree kernel headers.
- `TEST_GEN_PROGS := kcmp_test` declares the compiled test binary.
- `EXTRA_CLEAN := $(OUTPUT)/kcmp-test-file` removes the temporary file created by the test.
- `include ../lib.mk` imports common selftest rules.

## Control Flow

Make appends kernel header includes, declares `kcmp_test`, adds the runtime scratch file to cleanup, and delegates build/run/install behavior to `lib.mk`.

## Dependencies

It depends on `kcmp_test.c`, a C compiler, Linux syscall headers containing `linux/kcmp.h`, and kselftest `lib.mk`.

## Integration Points

Top-level kselftest and targeted `make -C tools/testing/selftests/kcmp` builds use this file. The cleanup rule keeps the generated `kcmp-test-file` from lingering in the output directory.

## Risks

If output paths or the test's scratch file name change, `EXTRA_CLEAN` can become stale. Header mismatches can break `struct kcmp_epoll_slot` or `KCMP_*` constants.

## Test and Build Signals

The build signal is a clean `kcmp_test` binary. Runtime signal is a TAP/kselftest pass from `kcmp_test` on a kernel with `__NR_kcmp` support and permission to compare the forked tasks.
