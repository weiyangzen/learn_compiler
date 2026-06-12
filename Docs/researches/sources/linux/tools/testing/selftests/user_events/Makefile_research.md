# Research: sources/linux/tools/testing/selftests/user_events/Makefile

## Purpose
Builds the user_events kselftest programs and registers their auxiliary settings file.

## Important APIs/Data Structures
Adds `-Wl,-no-as-needed -Wall $(KHDR_INCLUDES)` to `CFLAGS`, links with `-lrt -lpthread -lm`, sets `TEST_GEN_PROGS = ftrace_test dyn_test perf_test abi_test`, and includes `../lib.mk`.

## Control Flow
The selftests build framework compiles each listed C file into a generated program and stages `settings` as a test file.

## Dependencies
Depends on kernel UAPI headers for `linux/user_events.h`, tracing/perf headers, pthread/libm/librt, and kselftest harness headers.

## Integration Points
Connects the user_events ABI, dynamic event parser, ftrace, and perf tests to the standard selftests runner.

## Risks
All programs require root and tracefs/user_events runtime support even though build can succeed without them. Link flags are shared across all tests.

## Test/Build Signals
Build signal is four generated binaries; runtime skips occur through `user_events_selftests.h` when tracefs or user_events support is unavailable.
