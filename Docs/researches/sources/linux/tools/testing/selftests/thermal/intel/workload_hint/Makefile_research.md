# Research: sources/linux/tools/testing/selftests/thermal/intel/workload_hint/Makefile

## Purpose
Conditionally builds the Intel workload hint thermal selftest on native x86 builds.

## Important APIs/Data Structures
Normalizes `ARCH`, declares `TEST_GEN_PROGS := workload_hint_test` for x86, and includes `../../../lib.mk`.

## Control Flow
Make checks architecture first, then delegates compilation/running to kselftest common rules.

## Dependencies
Depends on native x86 and the parent selftest library makefile.

## Integration Points
Integrates the workload hint sysfs test into the Intel thermal selftest target set.

## Risks
As with the power floor Makefile, non-x86 or cross builds intentionally produce no test binary.

## Test/Build Signals
Build signal is successful compilation of `workload_hint_test` when the architecture gate is satisfied.
