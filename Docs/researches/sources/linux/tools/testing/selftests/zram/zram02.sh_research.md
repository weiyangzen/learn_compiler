# Research: sources/linux/tools/testing/selftests/zram/zram02.sh

## Purpose
Runs zram swap scenarios to validate compressed devices as swap backing storage.

## Important APIs/Data Structures
Uses functions from `zram_lib.sh` such as device setup, `zram_makeswap()`, `zram_swapoff()`, and cleanup helpers.

## Control Flow
The script configures one or more zram devices, initializes them for swap, enables swap, verifies the setup path, disables swap, and tears devices down.

## Dependencies
Depends on root privileges, `mkswap`/`swapon`/`swapoff`, zram sysfs controls, and the shared zram shell library.

## Integration Points
Covers the swap use case for zram in kselftest.

## Risks
Existing swap policy, memory pressure, missing utilities, or kernel zram limitations can alter outcomes.

## Test/Build Signals
Passing requires swap activation/deactivation on zram devices to succeed and cleanup to leave no configured devices.
