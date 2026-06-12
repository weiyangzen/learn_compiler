# Research: sources/linux/drivers/net/Kconfig

## Purpose
This Kconfig file is the top-level network device driver menu. It defines broad network-device support, core virtual/tunnel driver symbols, and sources subordinate driver families such as ARCnet.

## Important APIs/Data Structures
- `NETDEVICES` gates the entire network-device driver subtree.
- `NET_CORE` gates common software network devices such as bonding, dummy, WireGuard, OpenVPN offload, IFB, MACVLAN/IPVLAN, VXLAN, GENEVE, and AMT-related entries elsewhere in the file.
- `MII` is a tristate helper selected by multiple physical network drivers.
- `source` directives include additional Kconfig files such as team and hardware-family menus.

## Control Flow
There is no runtime control flow. The file controls symbol visibility, dependency propagation, and which subdirectory Kconfig files are parsed when network devices are enabled.

## Dependencies
Top-level visibility depends on `NET`. Individual entries depend on subsystems such as `INET`, `TLS`, crypto libraries, `SCSI && PCI`, `NETFILTER`, and tunnel/GRO helpers.

## Integration Points
The symbols defined here are consumed by `sources/linux/drivers/net/Makefile` and by subdirectory Makefiles. `source "drivers/net/arcnet/Kconfig"` ties the ARCnet Kconfig researched in this group into the broader network-device menu.

## Risks
This file is a central dependency hub; adding or changing selects can silently pull in crypto, tunnel, or packet-processing infrastructure. The comment warns that symbols below `NETDEVICES` should not repeat that dependency, so moving blocks can accidentally alter visibility.

## Test/Build Signals
Kconfig validation and allmodconfig/allyesconfig builds are the main signals. Driver-specific compile coverage depends on selected symbols and their dependency closures resolving cleanly.
