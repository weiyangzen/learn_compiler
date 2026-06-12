# Research: sources/linux/drivers/base/test/test_async_driver_probe.c

## Purpose

This file is a standalone kernel module that stress-tests synchronous versus asynchronous platform-driver probing. It measures whether drivers marked `PROBE_PREFER_ASYNCHRONOUS` avoid blocking registration/device-add paths and whether synchronous probes still block long enough to reflect the injected delay.

## Important APIs/Data Structures

- Global atomics `warnings`, `errors`, `timeout`, and `async_completed` track test outcomes.
- `test_probe()` is the shared probe body for both async and sync drivers.
- `async_driver` uses `PROBE_PREFER_ASYNCHRONOUS`; `sync_driver` uses `PROBE_FORCE_SYNCHRONOUS`.
- Arrays `async_dev[NR_CPUS * 2]` and `sync_dev[2]` hold the created platform devices.
- `test_platform_device_register_node()` creates a device and optionally assigns a NUMA node.

## Control Flow

- Module init first creates one async device per online CPU, each pinned to that CPU’s NUMA node.
- It then registers `async_driver` and measures how long registration takes. Because probe sleeps for five seconds, fast completion is evidence that probing happened asynchronously.
- The module registers a second batch of async devices and again expects quick return from device registration.
- It then creates one synchronous device, registers `sync_driver`, and expects registration to take at least half the injected delay. A second synchronous device is then added and is also expected to block long enough.
- While probes run, `test_probe()` either sleeps for `TEST_PROBE_DELAY` or, if forced timeout has been set, reports an error. For async probes it also checks NUMA-node affinity and records warnings on mismatches.
- If not all async probes finished by the time synchronous testing ends, the module forces timeout, unregisters everything, and reports failure.
- Module exit unregisters both drivers and all created devices.

## Dependencies

- Uses platform devices/drivers, delays, time/ktime helpers, NUMA APIs, CPU topology helpers, and module init/exit hooks.
- Depends on driver-core support for asynchronous probing behavior.

## Integration Points

- Activated by `CONFIG_TEST_ASYNC_DRIVER_PROBE` from the sibling Kconfig/Makefile.
- Exercises global driver-core async probing rather than a specific hardware path.
- Uses NUMA placement checks to validate that async probes run on the expected node when possible.

## Risks

- Timing-based assertions are intentionally coarse (`TEST_PROBE_THRESHOLD = delay / 2`) but still rely on system load not being extreme.
- The module creates many devices (`NR_CPUS * 2` async devices), so failure cleanup must remain correct to avoid leaks or double unregisters.
- The test conflates latency and async execution; if scheduler or workqueue behavior changes substantially, thresholds may need retuning.

## Test/Build Signals

- Built as a module when `CONFIG_TEST_ASYNC_DRIVER_PROBE` is enabled.
- Runtime signals are kernel log messages reporting registration durations, warnings, and final success/failure.
- Successful completion requires quick async registration, slow sync registration, zero unexpected warnings/errors, and all async probes finishing before forced timeout.
