# Research: sources/linux/drivers/net/ethernet/brocade/Kconfig

## Purpose
This Kconfig file introduces the vendor menu gate for QLogic/Brocade BR-series Ethernet devices. It controls whether the configurator exposes BR-series driver options and sources the BNA driver Kconfig when enabled.

## Important APIs/data structures
- `config NET_VENDOR_BROCADE` is a boolean vendor selector named "QLogic BR-series devices".
- It defaults to `y` and depends on `PCI`.
- The `if NET_VENDOR_BROCADE` block includes `drivers/net/ethernet/brocade/bna/Kconfig`.

## Control flow
Configuration flow is declarative: when PCI is available and `NET_VENDOR_BROCADE` is selected, the nested BNA driver option becomes visible. Selecting `N` hides the vendor-specific driver questions but does not by itself produce runtime code.

## Dependencies
The only explicit dependency is `PCI`. The sourced BNA configuration adds its own driver-level dependency and help text.

## Integration points
This file is sourced by the broader Linux Ethernet driver Kconfig tree. Its main integration point is exposing `CONFIG_BNA`, which the sibling Makefile uses to include the `bna/` subdirectory in the build.

## Risks
If the vendor gate is disabled, BNA cannot be configured even if the hardware is present. If the dependency is too broad or too narrow, the driver may be hidden on valid systems or offered where it cannot build. The default `y` affects configurator visibility, not direct driver enablement.

## Test/build signals
Configuration tests should verify that `CONFIG_BNA` is visible only when `CONFIG_PCI` and `CONFIG_NET_VENDOR_BROCADE` allow it. Build signals are correct traversal into `drivers/net/ethernet/brocade/bna/` when `CONFIG_BNA=m` or `y`.
