# Research: sources/linux/net/8021q/vlan.c

## Purpose
This file owns the main VLAN module lifecycle, legacy ioctl interface, VLAN device registration/unregistration, and netdevice notifier handling.

## Important APIs/data structures
- `vlan_group_prealloc_vid()` allocates split-array storage for a VID.
- `register_vlan_dev()` and `unregister_vlan_dev()` attach/detach VLAN netdevices to a real device.
- `register_vlan_device()` implements legacy ioctl creation.
- `vlan_device_event()` propagates lower-device events to VLAN uppers.
- `vlan_ioctl_handler()` implements legacy `vlan_ioctl_args` commands.
- `vlan_proto_init()` and `vlan_cleanup_module()` initialize and tear down the subsystem.

## Control flow
Registering a VLAN first adds the VID to the real device, initializes GVRP/MVRP applicants for the first VLAN, preallocates lookup storage, registers the netdevice, links it as an upper, transfers operstate, inserts it into the group array, and updates features. Unregistration reverses this: optional leave messages, group removal, upper unlink, netdevice queue unregister, applicant cleanup for the last VLAN, and VID deletion. The notifier handles VLAN proc entries for VLAN devices and propagates real-device changes such as address, MTU, features, up/down state, unregister, peer notifications, and hardware filter push/drop requests. Module init registers per-net proc state, netdevice notifier, optional registration protocols, rtnl link ops, and legacy ioctl handler.

## Dependencies
The file depends on RTNL locking, netdevice notifier APIs, RCU dereference helpers, `vlan_core.c` VID/filter functions, `vlan_dev.c` device helpers, `vlan_netlink.c`, optional GVRP/MVRP, and proc stubs from `vlanproc.h`.

## Integration points
Netlink creation flows through `register_vlan_dev()`, while legacy ioctl creation flows through `register_vlan_device()`. Lower netdevice events drive VLAN device state. Per-net proc setup is registered here.

## Risks
Registration has multiple rollback points; cleanup ordering must keep applicants, VID filters, upper links, and netdevice lifetime balanced. The notifier runs under RTNL assumptions and can unregister many VLANs while `vlan_info` is being destroyed. Legacy ioctl paths require capability checks and correct VLAN-device validation.

## Test/build signals
Build requires base VLAN objects and optional protocol/proc stubs. Runtime validation should cover netlink and ioctl create/delete, lower device up/down/address/MTU/feature changes, hardware filter push/drop events, namespace cleanup, and module unload after VLAN removal.
