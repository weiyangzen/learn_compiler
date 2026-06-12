# Research: sources/linux/drivers/ntb/Kconfig

## Purpose
This Kconfig file defines the top-level Non-Transparent Bridge subsystem menu and options. It enables the NTB framework, optional MSI interrupt forwarding, hardware driver submenus, test drivers, and the NTB transport client.

## Important APIs/Data Structures
The important symbols are `NTB`, `NTB_MSI`, and `NTB_TRANSPORT`. `NTB` is a tristate gated by `PCI`. `NTB_MSI` is a bool gated by `PCI_MSI`. `NTB_TRANSPORT` is a tristate client option.

## Control Flow
Kconfig control is declarative: when `NTB` is enabled, it sources `drivers/ntb/hw/Kconfig`, `drivers/ntb/test/Kconfig`, and exposes `NTB_MSI` and `NTB_TRANSPORT`. If `NTB` is disabled, the nested hardware/test/transport options are not visible.

## Dependencies
The top-level dependency is PCI. MSI support additionally depends on PCI MSI. Hardware and test dependencies are delegated to sourced Kconfig files.

## Integration Points
This file drives `drivers/ntb/Makefile` through `CONFIG_NTB`, `CONFIG_NTB_MSI`, and `CONFIG_NTB_TRANSPORT`. It also exposes hardware-specific configuration by sourcing the hardware Kconfig aggregator.

## Risks
Disabling `NTB` hides all downstream NTB hardware and clients. `NTB_MSI` is only a framework build option; hardware drivers still need explicit MSI support. The help text describes point-to-point PCIe NTB behavior and may not cover every multi-port or endpoint implementation.

## Test/Build Signals
Configuration tests should verify `CONFIG_NTB=m/y` builds `ntb.o`, `CONFIG_NTB_MSI=y` adds MSI framework support, hardware Kconfig menus appear only under `NTB`, and `CONFIG_NTB_TRANSPORT=m/y` builds `ntb_transport.o`.
