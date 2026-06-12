# Research: sources/linux/tools/testing/selftests/core/Makefile

## Purpose
This Makefile defines the build targets for the core selftests in this subset.

## Important APIs/Data Structures
It appends `-g $(KHDR_INCLUDES)` to `CFLAGS`, sets `TEST_GEN_PROGS := close_range_test unshare_test`, and includes `../lib.mk`.

## Control Flow
The file relies entirely on the shared kselftest `lib.mk` after declaring the program list and compiler flags.

## Dependencies
It depends on the kselftest build system, kernel headers, and source files for `close_range_test` and `unshare_test` in the same directory.

## Integration Points
These targets are part of the broader `tools/testing/selftests/core` suite. This Makefile is independent from the cgroup and clone3 tests except through shared kselftest infrastructure.

## Risks
There is no per-target specialization here; any special linker or compiler needs for the listed tests would have to be added explicitly. Missing `KHDR_INCLUDES` or source files will surface as build errors.

## Test/Build Signals
Successful build produces `close_range_test` and `unshare_test`. Failures are expected to be compile-time issues in the listed programs or missing kernel headers.
