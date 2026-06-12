# Research: sources/linux/tools/testing/selftests/locking/Makefile

## Purpose
This small Makefile registers the locking selftest shell program for ww_mutex kernel API testing. It intentionally avoids building binaries.

## Important APIs/Data Structures
The relevant kselftest variable is `TEST_PROGS := ww_mutex.sh`. The `all:` target is empty so an argument-less `make` does not accidentally invoke `run_tests` or attempt unsupported builds.

## Control Flow
`make` includes `../lib.mk`, which handles kselftest execution and installation behavior. The only local control is the empty `all` target and registration of the shell test.

## Dependencies
It depends on `../lib.mk` and the sibling `ww_mutex.sh` script. Runtime dependencies are deferred to the script and kernel module it loads.

## Integration Points
This Makefile plugs the wait/wound mutex module test into the broader selftests tree. The actual API test lives in the kernel module `test-ww_mutex`, not in a user-space binary here.

## Risks
Because there is no compile target, coverage depends entirely on the module existing in the tested kernel. The Makefile cannot catch missing module support at build time.

## Test/Build Signals
A build should be effectively a no-op beyond kselftest metadata handling. Runtime pass/fail/skip comes from `ww_mutex.sh` when `make run_tests` or the kselftest runner executes it.
