# Research: sources/linux/drivers/net/ethernet/cisco/Kconfig

## Purpose
This Kconfig file defines the top-level Cisco Ethernet vendor menu. It gates Cisco Ethernet driver options behind `NET_VENDOR_CISCO` and sources the enic driver configuration.

## Important APIs/data structures
The key symbol is `NET_VENDOR_CISCO`, a boolean defaulting to `y` and depending on `PCI`. When enabled, it sources `drivers/net/ethernet/cisco/enic/Kconfig`, which defines the `ENIC` driver option.

## Control flow
Kconfig control is simple: if `NET_VENDOR_CISCO` is disabled, Cisco-specific driver prompts are skipped; if enabled, the enic Kconfig file is included and the user can select Cisco VIC Ethernet NIC support.

## Dependencies
The only explicit dependency is `PCI`. The sourced enic configuration adds its own dependency and selections.

## Integration points
This file is integrated by the broader Ethernet Kconfig hierarchy outside the listed files. Within this subset, its only child is `cisco/enic/Kconfig`.

## Risks
Changing `NET_VENDOR_CISCO` affects visibility of all Cisco Ethernet driver prompts. Because the symbol defaults to `y`, disabling or tightening it could unexpectedly hide `ENIC` in existing configurations. The help text clarifies that the vendor symbol is a menu gate, not a driver build target itself.

## Test/build signals
Configuration signals are that `NET_VENDOR_CISCO=y` exposes `CONFIG_ENIC`, while `NET_VENDOR_CISCO=n` hides it. Build signals are downstream: `CONFIG_ENIC` should drive `cisco/Makefile` into the enic subdirectory.
