# Research: sources/linux/tools/testing/selftests/ptp/Makefile

## Purpose
Build recipe for PTP selftests, compiling `testptp`, linking librt, and registering `phc.sh` as a runnable script.

## Important APIs/Data Structures
Important make variables/rules: `CFLAGS` = `$(KHDR_INCLUDES)`; `TEST_GEN_PROGS` = `testptp`; `LDLIBS` = `-lrt`; `TEST_PROGS` = `phc.sh`.

## Control Flow
Make expands the listed variables, builds or installs the named generated programs/scripts, and delegates common targets to the included selftest make infrastructure.

## Dependencies
PTP hardware clock device/tooling.

## Integration Points
Integrated into `tools/testing/selftests/ptp`, combining the `testptp` utility with shell-level PHC validation.

## Risks
main risk is drift between the test assumptions and the kernel ABI or local tooling environment.

## Test/Build Signals
Build signal is successful make expansion of the listed test programs/files and inclusion of the shared selftest rules. Runtime signals come from the programs or scripts this recipe registers.
