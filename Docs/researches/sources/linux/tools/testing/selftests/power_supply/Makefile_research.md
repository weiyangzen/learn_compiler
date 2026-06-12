# Research: sources/linux/tools/testing/selftests/power_supply/Makefile

## Purpose
Registers the power-supply kselftest shell program and its helper script with the generic selftest build/run infrastructure.

## Important APIs/Data Structures
`TEST_PROGS` names `test_power_supply_properties.sh`; `TEST_FILES` installs `helpers.sh`; `include ../lib.mk` delegates common kselftest rules.

## Control Flow
There is no procedural control flow beyond make expansion. Generic `lib.mk` uses the variables to copy/install and run the shell test.

## Dependencies
Depends on the parent selftest make framework and the two shell files in this directory.

## Integration Points
Connects the power-supply property validator into `make kselftest` and installation targets.

## Risks
If helper names drift from the script source path, installed tests will fail at runtime even though the Makefile is small.

## Test/Build Signals
Build signal is successful selftest enumeration. Runtime signal comes from the shell test emitting KTAP results.
