# Research: sources/linux/net/bridge/br_mrp_netlink.c

## Purpose
`br_mrp_netlink.c` provides the rtnetlink parser and serializer for bridge MRP configuration and status. It validates nested MRP attributes, maps them into typed MRP command structures, calls the MRP core APIs, exports current MRP instance state, and raises port-open/lost-continuity notifications.

## Important APIs and Data Structures
- `br_mrp_parse()` is the main parser for `IFLA_BRIDGE_MRP` nested attributes.
- `br_mrp_fill_info()` serializes all MRP instances into `IFLA_BRIDGE_MRP_INFO` nests.
- `br_mrp_ring_port_open()` and `br_mrp_in_port_open()` update MRP lost-continuity flags and notify link changes.
- Parser helpers include `br_mrp_instance_parse()`, `br_mrp_port_state_parse()`, `br_mrp_port_role_parse()`, `br_mrp_ring_state_parse()`, `br_mrp_ring_role_parse()`, `br_mrp_start_test_parse()`, `br_mrp_in_state_parse()`, `br_mrp_in_role_parse()`, and `br_mrp_start_in_test_parse()`.
- Netlink policies cover all `IFLA_BRIDGE_MRP_*` command families and nested fields.

## Control Flow
- `br_mrp_parse()` fixes the bridge pointer when called through a port, rejects MRP configuration while STP is enabled, parses the top-level nested attributes, and dispatches each present command in a deterministic order.
- Instance parse requires ring ID, primary ifindex, and secondary ifindex; `RTM_SETLINK` adds an instance and other commands delete it.
- Port-level parsers require a valid `struct net_bridge_port *p` and call MRP port state/role setters.
- Ring/interconnect parsers require IDs plus state/role/test parameters, build small stack command structures, and call MRP core.
- `br_mrp_fill_info()` iterates `br->mrp_list` under RCU conventions and emits ring IDs, port ifindices, priority, states, roles, test interval/max-miss values, and monitor flags.
- Port-open helpers set or clear `BR_MRP_LOST_CONT` / `BR_MRP_LOST_IN_CONT` on the bridge port and emit `RTM_NEWLINK` notifications.

## Dependencies
- Depends on UAPI MRP attribute constants, generic netlink/rtnetlink attribute helpers, MRP core APIs from `br_mrp.c`, bridge port lookup, RCU list traversal, and `br_ifinfo_notify()`.
- Includes `br_private.h` and `br_private_mrp.h` for bridge and MRP definitions.

## Integration Points
- Called from bridge netlink configuration paths that pass `IFLA_BRIDGE_MRP`.
- Supplies user-visible status consumed by `ip link`/bridge tooling.
- Receives open/closed notifications from `br_mrp.c` software monitoring and switchdev/hardware callbacks through exported helper calls.

## Risks
- Attribute presence checks are the main validation barrier; missing or wrong-width fields must fail before core state changes.
- `br_mrp_parse()` can process multiple nested commands in one call, so earlier successful operations are not automatically rolled back if a later command fails.
- Port-level attributes require the caller to supply a port context; passing only a bridge for port state/role commands leads to core validation errors.
- The start-in-test missing-attribute error message mentions `RING_ID` although the parser requires `IN_ID`; callers should rely on extack context, not only text.

## Test and Build Signals
- Test netlink set/delete for MRP instances, port state/role, ring state/role, ring test start, interconnect state/role, and interconnect test start.
- Verify extack messages for missing attributes and STP-enabled rejection.
- Dump state after each operation and confirm `br_mrp_fill_info()` emits the expected port ifindices, roles, states, and test parameters.
