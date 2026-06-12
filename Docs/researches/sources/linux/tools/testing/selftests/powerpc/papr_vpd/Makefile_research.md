# Research: sources/linux/tools/testing/selftests/powerpc/papr_vpd/Makefile

## Purpose
Builds the `/dev/papr-vpd` vital product data selftest.

## Important APIs/Data Structures
Defines `TEST_GEN_PROGS := papr_vpd`, parent `noarg` delegation, shared make includes, and dependencies on `../harness.c` and `../utils.c`.

## Control Flow
The kselftest build compiles `papr_vpd.c` and links it with common PowerPC harness code.

## Dependencies
Depends on kselftest build files, PowerPC flags, and PAPR VPD UAPI headers consumed by the C source.

## Integration Points
Registers the PAPR VPD test program with the PowerPC selftest suite.

## Risks
The binary may build on systems without the runtime device, requiring the C test to skip appropriately.

## Test/Build Signals
Successful build creates `papr_vpd`; runtime signal is correct ioctl behavior against `/dev/papr-vpd`.
