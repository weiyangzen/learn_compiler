# Research: sources/linux/drivers/thermal/thermal_netlink.c

## Purpose
This file implements the thermal framework generic netlink family. It broadcasts thermal events and sampling data, handles userspace queries for zones/trips/cooling devices/governors/thresholds, and exposes privileged threshold mutation commands.

## Important APIs/Data Structures
Public notification APIs include `thermal_notify_tz_create/delete/enable/disable()`, trip up/down/change notifiers, cooling-device add/delete/state notifiers, `thermal_notify_tz_gov_change()`, threshold notifiers, `thermal_genl_sampling_temp()`, and exported `thermal_genl_cpu_capability_event()`. `struct param` is the internal encoder context. The file defines netlink policies, multicast groups, callback arrays `event_cb[]` and `cmd_cb[]`, `thermal_genl_ops[]`, and `thermal_genl_family`.

## Control Flow
Sampling and event helpers first check whether the relevant multicast group has listeners, allocate a genl skb, write a family header, encode attributes through the selected callback, and multicast the message. Command handlers parse `info->attrs`, look up zones or cooling devices, lock thermal zones where needed, encode replies, or call threshold helpers. Dump commands create nested lists for all thermal zones or cooling devices. Bind/unbind callbacks notify a blocking notifier chain when userspace joins or leaves multicast groups.

## Dependencies
It depends on generic netlink, notifier chains, UAPI thermal command/attribute IDs, `thermal_core.h`, zone and cooling iteration helpers, and `thermal_thresholds.c`.

## Integration Points
Thermal core lifecycle and governor code call the notification APIs. Userspace thermal daemons consume the family named by `THERMAL_GENL_FAMILY_NAME`. Threshold add/delete/flush commands integrate netlink administration with the in-kernel threshold list.

## Risks
Attribute encoding must remain synchronized with UAPI enums and policies. Some operations require `CAP_SYS_ADMIN`; missing that check on new mutating commands would be a security risk. Nested threshold/trip encoding returns `-EMSGSIZE` on callback failure, so large replies and malformed command IDs need coverage.

## Test/Build Signals
Build requires generic netlink and thermal core. Runtime signals include successful `thermal_netlink_init()`, visible family/groups, replies for `TZ_GET_ID`, `TZ_GET_TEMP`, and `CDEV_GET`, multicast events during zone/cooling changes, and permission denial for unprivileged threshold mutations.
