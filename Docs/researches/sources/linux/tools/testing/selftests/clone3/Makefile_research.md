# Research: sources/linux/tools/testing/selftests/clone3/Makefile

## Purpose
This Makefile defines the clone3 selftest build targets. It compiles the clone3 test programs with kernel header includes and links capability support for the checkpoint/restore capability test.

## Important APIs/Data Structures
It appends `-g -std=gnu99 $(KHDR_INCLUDES)` to `CFLAGS`, appends `-lcap` to `LDLIBS`, and sets `TEST_GEN_PROGS` to `clone3`, `clone3_clear_sighand`, `clone3_set_tid`, and `clone3_cap_checkpoint_restore`.

## Control Flow
The file delegates the actual build rules to `../lib.mk`. Its main role is variable setup before including the shared selftests make infrastructure.

## Dependencies
It depends on the kselftest make environment, kernel headers, a C99-capable compiler, and libcap development files for `-lcap`.

## Integration Points
The generated programs consume `clone3_selftests.h` and are used directly by the clone3 selftests suite. `cgroup_util.c` in the cgroup subset also includes the clone3 helper header, tying this directory to cgroup builds.

## Risks
Because `LDLIBS += -lcap` is global for these targets, environments lacking libcap can fail all clone3 target links rather than only the capability-specific program. Kernel headers must expose clone3 constants or the local header fallback must be sufficient.

## Test/Build Signals
Successful build produces all four `TEST_GEN_PROGS`. Link failures often point to missing libcap; compile failures usually indicate header or syscall-definition mismatch.
