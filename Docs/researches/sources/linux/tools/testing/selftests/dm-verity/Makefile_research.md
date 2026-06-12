# Research: sources/linux/tools/testing/selftests/dm-verity/Makefile

## Purpose
Registers the dm-verity keyring shell test with kselftest.

## Important APIs/Data Structures
Declares TEST_PROGS := test-dm-verity-keyring.sh and includes ../lib.mk.

## Control Flow
Delegates execution to the shared selftest framework.

## Dependencies
Runtime depends on root, dm-verity, OpenSSL, veritysetup, keyctl, loop devices, and dmsetup.

## Integration Points
Adds dm-verity keyring validation to the dm-verity selftest directory.

## Risks
The test is entirely runtime-driven and system-invasive because it loads/unloads dm-verity and creates loop/dm devices.

## Test/Build Signals
Successful kselftest execution invokes the shell script and returns its summary exit code.
