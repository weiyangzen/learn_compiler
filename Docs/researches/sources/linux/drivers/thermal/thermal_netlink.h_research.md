# Research: sources/linux/drivers/thermal/thermal_netlink.h

## Purpose
This header declares thermal generic netlink integration points and provides stubs when generic netlink thermal support is unavailable.

## Important APIs/Data Structures
It defines `struct thermal_genl_cpu_caps`, `enum thermal_genl_multicast_groups`, and `struct thermal_genl_notify`. It declares init/exit functions, multicast notifier registration, zone/cooling/trip/governor/threshold notifications, sampling notifications, and CPU capability events.

## Control Flow
With `CONFIG_THERMAL_NETLINK`, declarations bind callers to `thermal_netlink.c`. Without it, `thermal_netlink_init()` and all notification helpers return `0`, notifier registration returns `0`, and `thermal_netlink_exit()` is empty.

## Dependencies
The enabled path depends on thermal core object types, `struct notifier_block`, and UAPI group identifiers. The disabled path keeps callers independent from netlink.

## Integration Points
Thermal core code includes this header to send lifecycle and state-change events without conditional code at each call site. IPA or scheduler code can use CPU capability event declarations.

## Risks
Stub success can hide missing userspace observability when netlink is disabled. The enum includes only sampling and event groups; additions must stay aligned with `thermal_netlink.c` group arrays and UAPI constants.

## Test/Build Signals
Compile with `CONFIG_THERMAL_NETLINK=y` and disabled. Runtime signal with it enabled is family registration and multicast events; with it disabled, thermal operation should remain functional but no thermal genl family is present.
