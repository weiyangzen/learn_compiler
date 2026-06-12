# Research: sources/linux/tools/testing/selftests/pstore/Makefile

## Purpose
Build/install recipe for pstore selftests, listing runnable shell tests and shared helper files used across reboot phases.

## Important APIs/Data Structures
Important make variables/rules: `TEST_PROGS` = `pstore_tests pstore_post_reboot_tests`; `TEST_FILES` = `common_tests pstore_crash_test`.

## Control Flow
Make expands the listed variables, builds or installs the named generated programs/scripts, and delegates common targets to the included selftest make infrastructure.

## Dependencies
pstore backend, sysrq, and reboot state.

## Integration Points
Integrated into the pstore selftest workflow split across pre-crash, crash, and post-reboot phases, with `common_tests` providing shared state and logs.

## Risks
main risk is drift between the test assumptions and the kernel ABI or local tooling environment.

## Test/Build Signals
Build signal is successful make expansion of the listed test programs/files and inclusion of the shared selftest rules. Runtime signals come from the programs or scripts this recipe registers.
