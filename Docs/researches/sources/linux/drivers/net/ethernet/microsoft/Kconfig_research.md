# Research: sources/linux/drivers/net/ethernet/microsoft/Kconfig

## Purpose
This Kconfig file introduces the Microsoft Ethernet vendor menu and the Microsoft Azure Network Adapter driver option.

## Important APIs/data structures
`NET_VENDOR_MICROSOFT` is a boolean vendor gate that defaults to `y` and controls visibility of Microsoft network device options. `MICROSOFT_MANA` is a tristate option for Microsoft Azure Network Adapter support.

`MICROSOFT_MANA` depends on `PCI_MSI`, `PCI_HYPERV`, and either `X86_64` or little-endian `ARM64`. It selects `AUXILIARY_BUS`, `PAGE_POOL`, and `NET_SHAPER`.

## Control flow
Kconfig control flow is declarative. If `NET_VENDOR_MICROSOFT` is enabled, the `MICROSOFT_MANA` prompt is visible. If `MICROSOFT_MANA` is set to built-in or module and dependencies are satisfied, the makefiles can descend into the MANA driver directory.

## Dependencies
The dependency set reflects the driver's use of PCI/MSI-X, Hyper-V PCI infrastructure, architecture assumptions, auxiliary devices, page-pool receive buffering, and network shaper support. The help text notes module name `mana`.

## Integration points
This file integrates with the Ethernet driver Kconfig tree as the vendor-level control for Microsoft NICs. Its `MICROSOFT_MANA` symbol is consumed by the Microsoft makefiles to include the `mana/` directory and build `mana.o`.

## Risks
Configuration dependencies are a build boundary. If the source starts requiring more subsystems without updating this file, randconfig builds can fail. The help text says support is so far only on X86_64, while the dependency also allows little-endian ARM64, so documentation and configuration intent should be kept aligned.

## Test/build signals
Important build signals are `CONFIG_NET_VENDOR_MICROSOFT=y` exposing the option and `CONFIG_MICROSOFT_MANA=m` or `y` causing the MANA objects to build. Dependency coverage should be checked with x86_64, ARM64 little-endian, and negative configs lacking `PCI_MSI` or `PCI_HYPERV`.
