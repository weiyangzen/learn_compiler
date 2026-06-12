# Research: sources/linux/tools/testing/selftests/drivers/platform/x86/intel/ifs/Makefile

## Purpose
Kselftest Makefile for Intel In Field Scan platform-driver tests.

## Important APIs/Data Structures
Sets `TEST_PROGS := test_ifs.sh` and includes the selftest `lib.mk` five levels up.

## Control Flow
No compilation is needed; the shell script is staged and run by kselftest.

## Dependencies
Requires the generic kselftest make infrastructure and runtime availability of the IFS shell dependencies.

## Integration Points
Places `test_ifs.sh` into the platform/x86/intel/ifs selftest target.

## Risks
All real validation is deferred to a privileged shell script that manipulates CPUs, firmware images, and kernel modules.

## Test/Build Signals
Build/install success means the script is registered; runtime result codes are produced by `test_ifs.sh`.
