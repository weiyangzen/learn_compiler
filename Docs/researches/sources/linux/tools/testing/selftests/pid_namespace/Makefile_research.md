# Research: sources/linux/tools/testing/selftests/pid_namespace/Makefile

## Purpose
Builds PID namespace selftests for pid allocation limits, namespace init via setns, and a regression around ENOMEM after namespace init exits.

## Important APIs/Data Structures
Adds `-g $(KHDR_INCLUDES)` to `CFLAGS`, declares `TEST_GEN_PROGS = regression_enomem pid_max pidns_init_via_setns`, and imports `LOCAL_HDRS += $(selfdir)/pidfd/pidfd.h`.

## Control Flow
The kselftest `lib.mk` compiles the three C test programs with access to shared pidfd helper declarations.

## Dependencies
Depends on kselftest build infrastructure, kernel headers, and the pidfd helper header from the sibling selftest directory.

## Integration Points
Connects PID namespace tests to the broader kselftest runner and reuses pidfd helper wrappers for `clone3`, wait, and no-EINTR IO.

## Risks
Runtime tests require namespace operations and sometimes root or unprivileged user namespace support. Build success alone does not guarantee environment support.

## Test/Build Signals
Build success produces the three listed programs. Runtime status is reported by `kselftest_harness.h`.
