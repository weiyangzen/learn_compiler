# Research: sources/linux/net/tipc/netlink.c

## Purpose
`netlink.c` defines the TIPC generic netlink v2 interface: attribute policies, command-to-handler operation table, family registration, and shutdown.

## Important APIs/data structures
- `tipc_nl_policy[]` validates top-level TIPC netlink nests.
- Exported nested policies cover name table, monitor, socket, network, link, node, link/media/bearer properties, bearer, media, and UDP media attributes.
- `tipc_genl_v2_ops[]` maps v2 command IDs to handlers for bearer, socket, publication, link, media, node, net, name-table, monitor, peer removal, UDP remote IP, crypto key operations, and legacy-address query.
- `tipc_genl_family` defines the v2 family name/version, top-level policy, namespace support, module owner, operations, and reserved operation start.
- `tipc_netlink_start()` registers the family.
- `tipc_netlink_stop()` unregisters it.

## Control flow
Module startup calls `tipc_netlink_start()`, which registers `tipc_genl_family`. Generic netlink then dispatches commands to the appropriate handler via `tipc_genl_v2_ops[]`. Dump commands call subsystem dump callbacks; doit commands call setter/action callbacks. Compile-time conditionals add UDP media and crypto operations only when those features are enabled.

## Dependencies
- TIPC subsystem headers: `socket.h`, `name_table.h`, `bearer.h`, `link.h`, `node.h`, `net.h`, and `udp_media.h`.
- Generic netlink APIs and `struct nla_policy`.
- UAPI command and attribute IDs from Linux TIPC headers included through `core.h` and subsystem headers.
- Optional `CONFIG_TIPC_MEDIA_UDP` and `CONFIG_TIPC_CRYPTO` handlers.

## Integration points
- All major TIPC control-plane modules register their netlink handlers through this file's operation table.
- `netlink.h` exports `tipc_genl_family` and policy symbols for formatting replies and compatibility parsing.
- `netlink_compat.c` invokes v2 dump/doit handlers and policies to emulate the legacy TLV interface.

## Risks
- Policy and handler expectations must match. If a handler assumes an attribute not covered or typed here, malformed netlink input can reach subsystem code.
- Several operations use relaxed validation flags for backward compatibility; handlers must perform their own nested validation.
- Adding a command can affect legacy users, which is why the code keeps a separate compatibility family.
- Conditional operations change family contents across configurations, so command availability depends on build options.

## Test/build signals
- Build with combinations of UDP media and crypto options to verify conditional operation tables.
- Netlink tests should exercise each command with valid input, missing nests, malformed attributes, and dump interruption.
- Registration/unregistration errors are visible through module load/unload logs.
