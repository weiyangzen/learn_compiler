# Research: sources/linux/tools/testing/selftests/devices/error_logs/Makefile

## Purpose
Registers the device error log Python test with kselftest.

## Important APIs/Data Structures
Declares TEST_PROGS := test_device_error_logs.py and includes ../../lib.mk.

## Control Flow
Delegates execution and staging to the kselftest make framework.

## Dependencies
Depends on Python 3, ksft.py from the kselftest tree, /dev/kmsg access, and lib.mk.

## Integration Points
Adds the device error log scanner to the devices/error_logs selftest directory.

## Risks
No build artifacts are produced; runtime permissions and kernel log availability dominate behavior.

## Test/Build Signals
Successful kselftest invocation runs the Python script; pass can be a zero-test run if no device error logs are found.
