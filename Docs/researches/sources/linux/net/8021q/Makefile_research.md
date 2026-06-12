# Research: sources/linux/net/8021q/Makefile

## Purpose
This Makefile wires VLAN core and module objects into the kernel build.

## Important APIs/data structures
- `vlan_core.o` is built when `CONFIG_VLAN_8021Q` is enabled as either built-in or module.
- `8021q.o` is the composed VLAN module.
- Base module objects are `vlan.o`, `vlan_dev.o`, and `vlan_netlink.o`.
- Optional objects are `vlan_gvrp.o`, `vlan_mvrp.o`, and `vlanproc.o`.

## Control flow
Kbuild expands object lists according to configuration. `vlan_core.o` is kept outside the `8021q-y` aggregate so core receive/offload support is available in the needed linkage mode.

## Dependencies
The file depends on `CONFIG_VLAN_8021Q`, `CONFIG_VLAN_8021Q_GVRP`, `CONFIG_VLAN_8021Q_MVRP`, and `CONFIG_PROC_FS`.

## Integration points
It maps Kconfig choices to the files that implement VLAN netdevice lifecycle, per-device operations, netlink, optional registration protocols, and proc reporting.

## Risks
Incorrect object placement could break exported VLAN core symbols or module composition. Optional proc or registration protocol code must match stub declarations in headers when omitted.

## Test/build signals
Build matrix checks should verify symbol availability for built-in and modular VLAN, optional GVRP/MVRP inclusion, and procfs stubs when `CONFIG_PROC_FS` is off.
