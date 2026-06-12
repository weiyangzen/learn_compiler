# Research: sources/linux/tools/testing/selftests/prctl/Makefile

## Purpose
Build recipe for prctl selftests, enumerating TSC, anonymous-VMA-name, and process-name test executables.

## Important APIs/Data Structures
Important make variables/rules: `TEST_PROGS` = `disable-tsc-ctxt-sw-stress-test disable-tsc-on-off-stress-test \`.

## Control Flow
Make expands the listed variables, builds or installs the named generated programs/scripts, and delegates common targets to the included selftest make infrastructure.

## Dependencies
Linux prctl API.

## Integration Points
Integrated into the prctl selftest suite built by `tools/testing/selftests/prctl/Makefile`, targeting user-visible prctl ABI behavior.

## Risks
main risk is drift between the test assumptions and the kernel ABI or local tooling environment.

## Test/Build Signals
Build signal is successful make expansion of the listed test programs/files and inclusion of the shared selftest rules. Runtime signals come from the programs or scripts this recipe registers.
