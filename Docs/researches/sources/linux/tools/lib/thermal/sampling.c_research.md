# Research: sources/linux/tools/lib/thermal/sampling.c

## Purpose
Handles thermal sampling multicast messages, currently temperature samples.

## Important APIs/Data Structures
Public APIs are `thermal_sampling_init()`, `thermal_sampling_handle()`, `thermal_sampling_fd()`, and `thermal_sampling_exit()`. Internal `handle_thermal_sample()` dispatches to `th->ops->sampling.tz_temp`.

## Control Flow
Init connects a netlink socket and subscribes to the sampling group. Handle installs a custom valid-message callback, receives messages, parses attributes, and calls the temperature callback for `THERMAL_GENL_SAMPLING_TEMP`. Exit unsubscribes and disconnects.

## Dependencies
Uses `<thermal.h>`, `thermal_nl.h`, libnl callback/socket APIs, and thermal UAPI constants.

## Integration Points
External event loops can poll `thermal_sampling_fd()` and call `thermal_sampling_handle()` when readable.

## Risks
No callback-null guard is present before invoking `tz_temp`. Required attributes are assumed present. Init failure after connect can leave partial resources unless caller cleans up through broader teardown.

## Test/Build Signals
Test null handler, fd retrieval, sample dispatch, unknown command handling, subscription failure, and cleanup with mocked libnl or a kernel sampling source.
