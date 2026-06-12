# Research: sources/linux/tools/testing/selftests/livepatch/Makefile

## Purpose
Registers livepatch selftest scripts, helper binary, module directory, and support files with the kselftest build system.

## Important APIs/Data Structures
Defines `TEST_GEN_FILES`, `TEST_GEN_MODS_DIR`, `TEST_PROGS_EXTENDED`, `TEST_PROGS`, and `TEST_FILES`, then includes `../lib.mk`.

## Control Flow
The common `all` target builds `test_klp-call_getpid` and delegates kernel module builds to `test_modules`. The common runner executes the listed shell scripts.

## Dependencies
Depends on `lib.mk`, the livepatch scripts, `functions.sh`, `settings`, and the `test_modules` Makefile.

## Integration Points
This is the top-level entry for the livepatch selftest collection.

## Risks
Runtime tests require root, kbuild headers/modules support, livepatch, ftrace, sysfs/debugfs/tracing, and exact dmesg matching.

## Test/Build Signals
Successful build creates the helper binary and module artifacts. Successful run executes all listed livepatch shell scripts.
