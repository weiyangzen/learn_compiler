# Research: sources/linux/tools/testing/selftests/devices/error_logs/test_device_error_logs.py

## Purpose
Scans /dev/kmsg for device-associated error or more critical kernel log messages and reports one failing test per device with errors.

## Important APIs/Data Structures
Uses regexes for kmsg records and tag lines, os.set_blocking(False), ksft output helpers, PREFIX_ERROR=3, logs list, and error_log_per_device mapping.

## Control Flow
The script parses nonblocking /dev/kmsg into log dictionaries, groups entries with DEVICE tags and prefix <= error, sets the KTAP plan to the number of affected devices, prints messages for each, and marks each device failed.

## Dependencies
Requires Python 3, readable /dev/kmsg, and ../../kselftest/ksft.py importability.

## Integration Points
Registered as TEST_PROGS by the devices/error_logs Makefile and uses kernel kmsg DEVICE metadata produced by drivers.

## Risks
A clean system reports zero tests, which is intentional. Existing historical kernel log errors can fail the test even if unrelated to the current run.

## Test/Build Signals
No device errors prints No device error logs found and finishes with zero planned tests; any grouped device logs are reported as failures.
