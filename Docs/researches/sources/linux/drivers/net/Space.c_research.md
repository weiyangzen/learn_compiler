# Research: sources/linux/drivers/net/Space.c

## Purpose
This file preserves legacy boot-time network-device configuration and old ISA Ethernet autoprobe behavior. It records `netdev=`/`ether=` boot arguments and probes statically configured legacy devices during init.

## Important APIs/Data Structures
- `struct netdev_boot_setup` stores a device name and `struct ifmap` settings.
- `dev_boot_setup[NETDEV_BOOT_SETUP_MAX]` holds up to eight boot-time mappings.
- `netdev_boot_setup_check()` applies stored IRQ, base address, and memory ranges to a `net_device`.
- `probe_list2()` and `isa_probes[]` drive legacy ISA probe callbacks.

## Control Flow
Boot parameters are parsed by `netdev_boot_setup()` or `ether_boot_setup()` and added to `dev_boot_setup`. During `device_initcall(net_olddevs_init)`, units `eth0` through `eth7` are checked for boot-provided base addresses and probed through the ISA probe list unless already registered.

## Dependencies
The file depends on netdevice APIs, init setup parsing, `init_net`, legacy probe declarations from `<net/Space.h>`, and optional Kconfig symbols for ISA drivers such as `CONFIG_NE2000` and `CONFIG_CS89x0_ISA`.

## Integration Points
Legacy drivers can call `netdev_boot_setup_check()` to consume stored parameters. The top-level Makefile includes this file only under `CONFIG_NETDEV_LEGACY_INIT`.

## Risks
The fixed eight-entry boot table can silently reject additional settings. Autoprobe status is cached to avoid repeated unsafe probes, so a failed autoprobe can suppress subsequent attempts in the same boot. This code is intentionally legacy and assumes ISA-era probing semantics.

## Test/Build Signals
Build requires `CONFIG_NETDEV_LEGACY_INIT`. Runtime signals include boot argument parsing via `netdev=` or `ether=` and whether legacy ISA devices appear or skip probing based on configured base addresses.
