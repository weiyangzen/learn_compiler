# Research: sources/linux/tools/testing/selftests/powerpc/mce/Makefile

## Purpose
Builds the PowerPC machine-check exception selftest program for injecting a real-address error through VAS/NX interfaces.

## Important APIs/Data Structures
Defines `TEST_GEN_PROGS := inject-ra-err` and includes the shared kselftest and PowerPC flag makefiles. Declares dependency on `../harness.c`.

## Control Flow
The directory build compiles `inject-ra-err.c`, links it with the common harness, and exposes the binary to the selftest runner.

## Dependencies
Depends on `../../lib.mk`, `../flags.mk`, `../harness.c`, and headers in the mce directory such as `vas-api.h`.

## Integration Points
Connects the MCE test into the broader PowerPC selftest build while keeping the generated-program list local and small.

## Risks
The test needs privileged or hardware-specific device support at runtime, so build success does not guarantee executable coverage. Missing VAS ioctl definitions break compilation.

## Test/Build Signals
Successful build creates `inject-ra-err`; runtime signal is a harness pass, fail, or skip depending on device availability and signal behavior.
