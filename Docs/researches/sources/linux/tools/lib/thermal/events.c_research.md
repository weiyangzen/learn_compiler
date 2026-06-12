# Research: sources/linux/tools/lib/thermal/events.c

## Purpose
Subscribes to thermal event multicast messages and dispatches them to user-provided callbacks.

## Important APIs/Data Structures
Static `enabled_ops[]` records which event ids have callbacks. Public APIs are `thermal_events_init()`, `thermal_events_handle()`, `thermal_events_fd()`, and `thermal_events_exit()`. Uses `struct thermal_events_ops` from the public header and `struct thermal_handler_param`.

## Control Flow
Init marks enabled callbacks, connects a netlink socket, and subscribes to the thermal event group. Handle installs `handle_thermal_event()` as the valid-message callback and receives messages. The handler parses attributes, filters disabled events, and switches on event command id to call the matching operation.

## Dependencies
Uses `<thermal.h>`, `thermal_nl.h`, libnl message/callback APIs, and thermal generic-netlink constants.

## Integration Points
External users create `thermal_ops.events` callbacks and use the returned fd in an event loop or call handle directly.

## Risks
`enabled_ops` is static global state, so multiple handlers with different callback sets can interfere. The handler assumes required attributes are present before `nla_get_*`. The governor-change case references `THERMAL_GENL_ATTR_GOV_NAME`, while other code uses `THERMAL_GENL_ATTR_TZ_GOV_NAME`, so compatibility depends on UAPI aliases.

## Test/Build Signals
Test callback enable filtering, each event id dispatch, missing attributes, multiple handler initialization, fd retrieval, unsubscribe/disconnect cleanup, and integration with a netlink event source.
