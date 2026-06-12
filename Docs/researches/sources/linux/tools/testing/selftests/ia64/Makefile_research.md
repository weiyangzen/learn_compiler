# Research: sources/linux/tools/testing/selftests/ia64/Makefile

## Purpose

This Makefile defines the IA-64 selftest target for the aliasing memory mapping test. It tells the kselftest build system to build and run `aliasing-test`.

## Important APIs and Data Structures

- `TEST_PROGS := aliasing-test` registers `aliasing-test` as a test program.
- `all: $(TEST_PROGS)` makes the binary the default build target.
- `include ../lib.mk` imports kselftest build and install rules.
- `clean` removes the generated test binary.

## Control Flow

When kselftest descends into `tools/testing/selftests/ia64`, `all` builds `aliasing-test`. The included `lib.mk` supplies common kselftest behavior for building, installing, and running `TEST_PROGS`. The local `clean` target deletes the binary with `rm -fr`.

## Dependencies

The Makefile depends on `../lib.mk`, the local `aliasing-test.c` source, a C compiler, and the broader kselftest make environment.

## Integration Points

It integrates the IA-64 aliasing test into the selftests hierarchy. By listing the binary in `TEST_PROGS`, it makes the compiled executable visible to standard kselftest run/install flows.

## Risks

The file has no architecture guard of its own, so higher-level selection or runtime environment must ensure the test is built and run where meaningful. Because `TEST_PROGS` names a compiled binary rather than a script, build failures prevent test execution.

## Test/Build Signals

Build success produces the `aliasing-test` executable. `make clean` removes it. Kselftest run signals are produced by the executable itself, not by this Makefile.
