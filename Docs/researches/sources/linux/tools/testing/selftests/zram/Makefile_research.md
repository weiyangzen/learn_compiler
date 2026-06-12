# Research: sources/linux/tools/testing/selftests/zram/Makefile

## Purpose
Declares the zram kselftest shell scripts to be installed and run by the selftest harness.

## Important APIs/Data Structures
Sets `TEST_PROGS` for `zram.sh`, `zram01.sh`, `zram02.sh`, and `zram_lib.sh` and includes the common kselftest library makefile.

## Control Flow
The kselftest build reads the variables, installs the scripts, and delegates execution to the shell entry points.

## Dependencies
Depends on the selftests `lib.mk` infrastructure and shell scripts in the same directory.

## Integration Points
Connects zram tests to the generic Linux selftest build/install/run workflow.

## Risks
Incorrect `TEST_PROGS` entries can omit helper scripts or run helpers directly when only sourced behavior is intended.

## Test/Build Signals
`make -C tools/testing/selftests/zram` should stage the listed scripts; runtime results come from the shell tests.
