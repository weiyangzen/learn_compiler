# Research: sources/linux/include/linux/drbd_genl.h

## Purpose
This header defines the DRBD generic netlink schema using the `GENL_*` macro framework.

## Important APIs/data structures
- `GENL_struct()` declarations define top-level nested attributes for config replies, context, disk config, resource options, network config, role changes, resize parameters, state info, verification ranges, UUID commands, timeout/disconnect/detach parameters, resource/device/connection/peer info, statistics, notification headers, and helper info.
- `GENL_mc_group(events)` defines the DRBD multicast event group.
- `GENL_notification()` and `GENL_op()` declarations define DRBD events and administrative commands, including status dumps, resource/device/connection management, connect/disconnect, attach/detach, role changes, resize, invalidation, sync pause/resume, suspend/resume I/O, outdate, initial state, and helper notifications.
- Field macros encode required/invariant/sensitive flags, default values from DRBD limits, string/binary sizes, and numeric field types.

## Control flow
The header is consumed by `genl_magic_struct.h` or `genl_magic_func.h` in different inclusion contexts. In one context it generates enums/structures; in another it generates netlink policies, conversion helpers, operations, multicast groups, and registration glue. Runtime control flow is then driven by generic netlink command dispatch to handlers named in the `GENL_op()` declarations.

## Dependencies
It depends on the DRBD constants and defaults from `drbd.h` and `drbd_limits.h` through the generation context, plus the `genl_magic_*` macro framework.

## Integration points
This is the central schema bridge between DRBD kernel administration and userspace tools. It binds attribute IDs, request payloads, dump operations, notifications, multicast events, default values, and handler names into one generated netlink API.

## Risks
Attribute numbers, command numbers, required flags, and field names are ABI-sensitive. Duplicate field names are forbidden by the generator model. Sensitive fields such as shared secrets must remain marked correctly. Defaults must track `drbd_limits.h`, and optional/invariant flags must match handler behavior.

## Test/build signals
Build signals include successful macro expansion in both structure and function-generation contexts. Runtime signals include netlink policy validation, successful admin commands, correct dumps, and userspace receiving expected event multicast payloads.
