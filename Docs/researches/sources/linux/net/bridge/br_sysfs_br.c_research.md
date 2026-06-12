# Research: sources/linux/net/bridge/br_sysfs_br.c

## Purpose

`br_sysfs_br.c` implements the legacy sysfs interface for bridge-wide attributes. It exposes bridge STP parameters and status, group forwarding controls, group address, FDB flush and binary FDB readout, multicast options, bridge netfilter toggles, VLAN options, and the `brif` directory that links bridge ports.

## Important APIs/Data Structures

Exported functions are `br_sysfs_addbr()` and `br_sysfs_delbr()`. The central helper `store_bridge_parm()` handles permission checks, numeric parsing, RTNL locking, setter invocation, netdevice state notification, and extack logging. Attribute definitions are `DEVICE_ATTR_*` objects collected in `bridge_attrs[]` and `bridge_group`. The binary FDB export is `bridge_forward`, backed by `brforward_read()`.

Important setters wrap STP (`br_set_forward_delay()`, `br_set_hello_time()`, `br_set_max_age()`, `br_set_ageing_time()`, `br_stp_set_enabled()`, `br_stp_set_bridge_priority()`), multicast, netfilter option toggles, VLAN filtering/protocol/default PVID/stats, FDB flush, and boolean bridge options.

## Control Flow

When a bridge netdevice is created, `br_sysfs_addbr()` creates the `bridge` attribute group under the device kobject, creates the binary `brforward` FDB file, and creates the `brif` kobject used for per-port symlinks. Failure unwinds previously created sysfs objects. Deletion releases `brif`, removes the binary FDB file, and removes the attribute group.

For most writable attributes, sysfs store calls go through `store_bridge_parm()`: require `CAP_NET_ADMIN` in the bridge net namespace, parse an unsigned long, acquire RTNL with restart-on-contention semantics, call a bridge setter, issue `netdev_state_change()` on success, log extack messages, and unlock RTNL. `group_addr_store()` has custom parsing and validation because it accepts a MAC address. `brforward_read()` enforces record-aligned reads and delegates FDB serialization to `br_fdb_fillbuf()`.

## Dependencies

The file depends on sysfs/kobject/device infrastructure, capability checks, RTNL, Ethernet address parsing, bridge STP, multicast, netfilter, VLAN, FDB, and option helpers declared in `br_private.h`. Attribute availability is controlled by `CONFIG_BRIDGE_IGMP_SNOOPING`, `CONFIG_IPV6`, `CONFIG_BRIDGE_NETFILTER`, and `CONFIG_BRIDGE_VLAN_FILTERING`.

## Integration Points

This is a management-plane integration for userspace through `/sys/class/net/<bridge>/bridge/` and `/sys/class/net/<bridge>/brforward`. It overlaps heavily with netlink, and the source explicitly says new options should be added with netlink support only. Port sysfs symlinks are coordinated with `br_sysfs_if.c` through the `br->ifobj` directory.

## Risks

Sysfs remains a legacy API, so behavior must remain backward compatible even when netlink is preferred. Store paths must consistently require privileges and RTNL to avoid racing with device deletion or concurrent configuration. Attribute units are USER_HZ clock ticks, not raw jiffies, and incorrect conversion would break scripts. Binary FDB reads must stay record-aligned or userspace readers can misparse entries.

## Test/Build Signals

Runtime tests should create a bridge and verify the `bridge` group, `brforward`, and `brif` directory appear and disappear. Attribute tests should read/write STP timers, ageing time, STP state, group address, group forwarding mask, multicast controls, netfilter toggles, and VLAN controls where configured. Permission tests should fail without `CAP_NET_ADMIN`. FDB binary reads should reject unaligned offsets and return whole `struct __fdb_entry` records.

