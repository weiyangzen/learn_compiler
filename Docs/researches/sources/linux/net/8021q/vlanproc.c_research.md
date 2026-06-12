# Research: sources/linux/net/8021q/vlanproc.c

## Purpose
This file provides the optional `/proc/net/vlan` reporting interface for VLAN configuration and per-device statistics.

## Important APIs/data structures
- `vlan_proc_init()` creates `/proc/net/vlan` and `/proc/net/vlan/config`.
- `vlan_proc_cleanup()` removes per-net proc entries.
- `vlan_proc_add_dev()` and `vlan_proc_rem_dev()` create/remove per-VLAN files.
- `vlan_seq_ops` backs the config listing.
- `vlandev_seq_show()` prints detailed stats and priority mappings for one VLAN device.

## Control flow
Per-net VLAN initialization creates the proc directory and config file. VLAN netdevice register/change/unregister events call add/remove helpers from `vlan.c`. Reading the config file starts under RCU, emits a header and current naming type, then iterates netdevices and lists VLAN devices with VID and real device. Reading a per-device file checks that the private pointer still describes a VLAN device, fetches stats, prints identifiers, counters, real device, ingress map, and RCU-protected egress map entries.

## Dependencies
The file depends on procfs, seq_file, net namespace generic storage, netdevice iteration, VLAN private data, and RCU for egress mappings.

## Integration points
`vlan.c` calls proc init/cleanup through per-net operations and per-device add/remove through netdevice notifications. `vlanproc.h` provides stubs when procfs is disabled.

## Risks
Proc filenames use VLAN device names; the code rejects a device named `config` to avoid colliding with the config file. Device rename handling must remove and recreate entries. Readers rely on device lifetime rules while proc entries exist.

## Test/build signals
Build requires `CONFIG_PROC_FS`. Runtime tests should inspect `/proc/net/vlan/config`, per-device files, rename behavior, namespace cleanup, disabled procfs stubs, and QoS map display.
