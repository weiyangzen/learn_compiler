# Research: sources/linux/drivers/net/ieee802154/mac802154_hwsim.h

## Purpose
UAPI-like local header defining the Generic Netlink command and attribute identifiers used by `mac802154_hwsim.c` for simulated IEEE 802.15.4 radio and edge management.

## Important APIs/Data Structures
- Command enum: radio get/set/new/delete and edge get/set/delete/new identifiers.
- Attribute enum: radio ID, one nested radio edge, and a nested edge list.
- Edge attribute enum: endpoint radio ID and per-edge LQI.
- Max macros advertise the highest valid command/attribute values to netlink policy and family declarations.

## Control Flow
This header has no executable control flow. Its definitions are consumed when building netlink policies, switchable command handlers, dumps, and nested attribute serialization in the simulator implementation.

## Dependencies
- Plain C preprocessor include guard; no direct includes.
- Semantic dependency on Linux Generic Netlink conventions and on `mac802154_hwsim.c` using the exact enum values and max macros.

## Integration Points
- `mac802154_hwsim.c` uses these constants for `genl_small_ops`, `nla_policy` arrays, `nla_put_*()` serialization, nested parsing, and command dispatch.
- Userspace tools that speak the hwsim netlink protocol must match these command and attribute numbers.

## Risks
- The macro `MAC802154_HWSIM_CMD_MAX` references `__MAC802154_HWSIM_MAX`, while the enum declares `__MAC802154_HWSIM_CMD_MAX`. That mismatch is a compile-time risk if the macro is used.
- Reordering enum values would be an ABI break for any existing userspace client.
- The comments refer to edge attributes generically; implementation and documentation must stay aligned to avoid malformed nested netlink messages.

## Test/Build Signals
- Compile the hwsim source that includes this header; macro name mistakes should surface at build time when used.
- Runtime compatibility is signaled by successful Generic Netlink operations for radio and edge creation, deletion, dumping, and LQI updates.
