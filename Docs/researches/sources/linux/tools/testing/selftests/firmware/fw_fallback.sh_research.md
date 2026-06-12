# Research: sources/linux/tools/testing/selftests/firmware/fw_fallback.sh

## Purpose
Tests sysfs firmware fallback loading, cancellation, timeout behavior, signal handling, and custom fallback requests.

## Important APIs/Data Structures
Uses `$DIR/trigger_request`, per-firmware `loading` and `data` files, `/sys/class/firmware/timeout`, helper functions `load_fw`, `load_fw_cancel`, `load_fw_custom`, and `load_fw_custom_cancel`.

## Control Flow
After common setup, it waits for fallback sysfs nodes, writes `loading=1`, streams firmware data, completes with `loading=0`, or cancels with `loading=-1`. It runs main fallback tests when fallback is configured and always attempts custom fallback tests.

## Dependencies
Requires firmware user helper/fallback support for the main path, test firmware device, root, and sourced `fw_lib.sh`.

## Integration Points
Run directly by `fw_run_tests.sh` under different emulated fallback policies.

## Risks
Distribution udev rules may immediately cancel fallback requests. Timing loops use short counters and may be sensitive on slow systems.

## Test/Build Signals
Pass messages include timeout, comparison, fallback, cancellation, SIGCHLD, and custom fallback success; failures exit nonzero or skip unsupported triggers.
