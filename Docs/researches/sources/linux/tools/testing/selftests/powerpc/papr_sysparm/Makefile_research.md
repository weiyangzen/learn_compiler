# Research: sources/linux/tools/testing/selftests/powerpc/papr_sysparm/Makefile

## Purpose
Builds the `/dev/papr-sysparm` ioctl selftest.

## Important APIs/Data Structures
Defines `TEST_GEN_PROGS := papr_sysparm`, a parent `noarg` delegation target, `top_srcdir`, shared make includes, and dependencies on `../harness.c` and `../utils.c`.

## Control Flow
Normal kselftest build compiles `papr_sysparm.c` and links it with shared harness/utils.

## Dependencies
Depends on kselftest lib, PowerPC flags, and kernel UAPI headers for PAPR sysparm used by the C source.

## Integration Points
Registers the PAPR system-parameter test with the PowerPC selftest runner.

## Risks
Runtime device-node availability is platform/kernel dependent, so build coverage is separate from functional coverage.

## Test/Build Signals
Successful build creates `papr_sysparm`; runtime pass indicates ioctl behavior matches the tested contract.
