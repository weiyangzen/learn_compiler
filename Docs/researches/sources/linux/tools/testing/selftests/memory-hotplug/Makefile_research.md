# Research: sources/linux/tools/testing/selftests/memory-hotplug/Makefile

## Purpose
This Makefile registers the memory hotplug shell selftest and provides a convenience target for a fuller run.

## Important APIs/Data Structures
It declares an empty `all:` target, includes `../lib.mk`, and sets `TEST_PROGS := mem-on-off-test.sh`. The `run_full_test` target runs the script with `-r 10` and prints a pass/fail summary.

## Control Flow
Normal kselftest execution runs the registered shell script. `run_full_test` directly invokes `/bin/bash ./mem-on-off-test.sh -r 10` and maps shell success to a printed status.

## Dependencies
It depends on the shell script and kselftest `lib.mk`. Runtime dependencies are root, sysfs/debugfs, hotpluggable memory, and optional error-inject module support.

## Integration Points
This Makefile connects memory block online/offline testing to the kselftest tree while keeping all logic in the shell script.

## Risks
The default `all` does not validate runtime prerequisites. The full target can alter memory block state and should only run in suitable environments.

## Test/Build Signals
Build is essentially metadata registration. Runtime pass/fail comes from `mem-on-off-test.sh`; `run_full_test` prints `memory-hotplug selftests: [PASS]` or `[FAIL]`.
