# Research: sources/linux/net/bridge/Makefile

## Purpose
The bridge Makefile assembles the Linux bridge module/object from core forwarding files and optional feature objects selected by Kconfig. It also delegates bridge netfilter and bridge-specific netfilter extension builds.

## Important APIs and Data Structures
`obj-$(CONFIG_BRIDGE) += bridge.o` is the module/object entry. `bridge-y` lists core bridge objects: generic init, device operations, FDB, forwarding, interface management, input, ioctl, STP, netlink, tunnel netlink, and ARP/ND proxy support.

Conditional additions include sysfs files, bridge netfilter core glue, multicast snooping/MDB/EHT, VLAN filtering/tunnel/options/MST, switchdev, MRP, and CFM. `br_netfilter-y` defines the bridge netfilter module internals, with IPv6 support included by configuration substitution.

## Control Flow
Kbuild first builds `bridge.o` when `CONFIG_BRIDGE` is enabled. It links all `bridge-y` objects and appends feature objects according to configuration. Bridge netfilter is separate: `obj-$(CONFIG_BRIDGE_NETFILTER) += br_netfilter.o`, while `bridge-$(subst m,y,$(CONFIG_BRIDGE_NETFILTER)) += br_nf_core.o` ensures the bridge core has netfilter glue when bridge netfilter is built as either module or built-in.

## Dependencies
The file depends on symbols from bridge Kconfig, sysfs, bridge netfilter, IPv6, multicast snooping, VLAN filtering, switchdev, generic netfilter, MRP, and CFM. The object lists assume matching C files and stubs exist for disabled feature combinations.

## Integration Points
This is the bridge build integration point for `br.c`, `br_device.c`, `br_arp_nd_proxy.c`, `br_cfm.c`, `br_cfm_netlink.c`, and many neighboring bridge components. It also descends into `netfilter/` when generic netfilter is enabled.

## Risks
The distinction between code linked into `bridge.o` and the separate `br_netfilter.o` module is subtle. Incorrect conditional linkage can create missing symbols, duplicate feature registration, or bridge behavior that compiles but lacks runtime netlink support.

Adding a new bridge feature requires both Kconfig and Makefile changes, plus disabled-feature stubs where other bridge files call into it unconditionally.

## Test and Build Signals
Build matrix coverage should include bridge built-in and module configurations, bridge netfilter built-in/module/disabled, IPv6 enabled/disabled, and optional CFM/MRP/VLAN/multicast/switchdev combinations. Runtime module load/unload and netlink feature smoke tests validate object ordering and init/exit dependencies.
