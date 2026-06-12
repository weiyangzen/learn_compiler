# Research: sources/linux/tools/testing/selftests/uevent/Makefile

## Purpose
Builds and installs the uevent filtering selftest binary for the kernel selftests framework.

## Important APIs/Data Structures
Defines `BINARIES := uevent_filtering`, appends `-Wl,-no-as-needed -Wall` to `CFLAGS`, adds the binary to `TEST_PROGS`, and provides a direct `$(CC)` link rule using `$(CFLAGS)`, `$(LDFLAGS)`, and `$(LDLIBS)`.

## Control Flow
Includes `../lib.mk`, declares the generated test binary, maps it into `TEST_PROGS`, and builds `uevent_filtering` from `uevent_filtering.c` through the explicit rule.

## Dependencies
Depends on the selftests `lib.mk`, the system C compiler, kselftest harness headers, and libc/netlink headers used by the C source.

## Integration Points
Registers `uevent_filtering` with the selftests runner so it is copied/executed as a test program in the uevent suite.

## Risks
The linker flag choice is global for this small directory. Unsupported compiler/linker behavior or missing harness headers will fail the build.

## Test/Build Signals
Build signal is creation of the `uevent_filtering` executable and inclusion in `TEST_PROGS`; runtime signal comes from the harness test result.
