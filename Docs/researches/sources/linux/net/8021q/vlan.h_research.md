# Research: sources/linux/net/8021q/vlan.h

## Purpose
This private VLAN header defines shared data structures, inline lookup helpers, and cross-file prototypes for the 802.1Q implementation.

## Important APIs/data structures
- `enum vlan_protos` indexes C-tag and S-tag protocol families.
- `struct vlan_group` stores per-protocol split arrays of VLAN netdevice pointers.
- `struct vlan_info` is attached to a real device and owns the group, VID list, auto VID 0 flag, and RCU lifetime.
- `vlan_proto_idx()`, `vlan_group_get_device()`, `vlan_group_set_device()`, and `vlan_find_dev()` implement fast VID lookup.
- Prototypes connect `vlan.c`, `vlan_core.c`, `vlan_dev.c`, netlink, proc, GVRP, and MVRP.

## Control flow
Runtime code uses this header's lookup helpers under RCU or RTNL. VLAN IDs are mapped into one of eight allocated array parts per protocol, giving constant-time lookup once a part has been allocated. Optional GVRP/MVRP functions become real declarations or no-op stubs depending on configuration.

## Dependencies
The header depends on `linux/if_vlan.h`, per-CPU stats synchronization, lists, netdevice types, and proc declarations when procfs is enabled.

## Integration points
All listed VLAN implementation files include this header. It also exposes `vlan_link_ops` and `vlan_net_id` across VLAN module components.

## Risks
The split-array design intentionally trades memory for O(1) lookup; changes to VLAN ID space would require algorithm changes. The memory barrier pairing between preallocation and lookup is important for RCU readers. Callers must honor the documented RCU or RTNL requirements around `vlan_find_dev()`.

## Test/build signals
Build tests should include procfs and non-procfs configurations, GVRP/MVRP enabled and disabled, and both 802.1Q/802.1ad protocols. Runtime lookup tests should exercise sparse VLAN IDs across split-array boundaries.
