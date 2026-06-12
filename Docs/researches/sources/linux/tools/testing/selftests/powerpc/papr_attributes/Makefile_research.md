# Research: sources/linux/tools/testing/selftests/powerpc/papr_attributes/Makefile

## Purpose
Builds the PAPR attributes selftest binary.

## Important APIs/Data Structures
Defines `TEST_GEN_PROGS := attr_test`, sets `top_srcdir`, includes kselftest and PowerPC flags, and declares dependencies on `../harness.c` and `../utils.c`.

## Control Flow
The makefile compiles `attr_test.c` with shared harness/utils and exposes the resulting binary to the selftest runner.

## Dependencies
Depends on `../../lib.mk`, `../flags.mk`, shared harness/util sources, and local `attr_test.c`.

## Integration Points
Connects PAPR attribute sysfs validation into the PowerPC selftest build.

## Risks
Build success does not ensure runtime PAPR/sysfs availability. Missing shared utility dependencies would cause link errors.

## Test/Build Signals
Successful build creates `attr_test`; runtime pass depends on the expected PAPR attribute files being present and well-formed.
