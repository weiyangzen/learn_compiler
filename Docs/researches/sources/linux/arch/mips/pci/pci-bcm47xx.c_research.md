# Research: sources/linux/arch/mips/pci/pci-bcm47xx.c

## Purpose
Provides BCM47xx PCI BIOS hooks that delegate per-device initialization and IRQ mapping to either the SSB or BCMA interconnect layer.

## Important APIs/Data Structures
Exports `pcibios_map_irq` and `pcibios_plat_dev_init`. Internal helpers are `bcm47xx_pcibios_plat_dev_init_ssb` and `bcm47xx_pcibios_plat_dev_init_bcma`. The behavior is keyed off `bcm47xx_bus_type`.

## Control Flow
`pcibios_map_irq` always returns 0, leaving real IRQ assignment to `pcibios_plat_dev_init`. That init hook dispatches to either the SSB or BCMA helper, both of which perform bus-specific platform initialization, ask their respective bus layer to map the IRQ, reject software interrupt IDs below 2, and then write the result into `dev->irq`.

## Dependencies
Depends on optional SSB and BCMA subsystem APIs, plus the BCM47xx bus-type global.

## Integration Points
This file is a thin adapter between generic PCI enumeration and the SoC internal interconnect code that actually knows how PCI devices are wired on BCM47xx platforms.

## Risks
The unusual choice to leave `pcibios_map_irq` returning 0 means correct operation depends on all callers reaching `pcibios_plat_dev_init`. It is also configuration-sensitive: behavior changes materially depending on whether SSB or BCMA support is built and selected at runtime.

## Test/Build Signals
Runtime signals are successful SSB/BCMA-specific init, valid IRQs greater than 1 being assigned to discovered PCI devices, and error logs when mapping fails.
