# Research: sources/linux/arch/powerpc/platforms/52xx/mpc52xx_pci.c

## Purpose
This file provides MPC52xx PCI host-bridge support: config-space accessors, bridge window programming, host-controller allocation, and board-level PCI discovery.

## Important APIs/Data Structures
`struct mpc52xx_pci` mirrors the on-chip PCI bridge registers. `mpc52xx_pci_ops` supplies config-space reads/writes. Public entry points are `mpc52xx_add_bridge()` and `mpc52xx_setup_pci()`.

## Control Flow
PCI enumeration begins with `mpc52xx_setup_pci()`, which finds a matching DT PCI node and delegates to `mpc52xx_add_bridge()`. That function parses resources and bus-range, installs `ppc_md.pcibios_fixup_resources`, allocates a PCI controller, maps bridge registers, processes OF ranges, and calls `mpc52xx_pci_setup()` to program inbound windows, outbound BARs, and timing/control registers. Config-space accesses use memory-mapped address/data windows and optionally take an erratum path for type-1 cycles when `CONFIG_PPC_MPC5200_BUGFIX` is enabled.

## Dependencies
Depends on PCI core helpers, OF resource parsing, MPC52xx register definitions, and machine hooks in `ppc_md`.

## Integration Points
Board files use `mpc52xx_setup_pci()` as their `.discover_phbs` hook. The fixup hook rewrites discovered resources before normal PCI assignment.

## Risks
The bridge programming is tightly coupled to OF ranges and silicon quirks. Misdescribed resources or missing bus-range data change enumeration behavior. The config-space erratum workaround only applies when explicitly configured.

## Test/Build Signals
Build signals are successful registration of the PCI ops and bridge helpers. Runtime indicators include debug prints for resource windows, warnings when `bus-range` is missing, and successful enumeration of the host bridge.
