# Research: sources/linux/arch/powerpc/platforms/52xx/efika.c

## Purpose
This file implements the Efika 5K2 platform port. It provides RTAS-backed PCI config access, CPU-info reporting, PM wakeup preparation, and the machine descriptor for this MPC5200B-based system.

## Important APIs/Data Structures
Key structures are `rtas_pci_ops` for PCI config space and the `define_machine(efika)` descriptor. Important helpers include `efika_pcisetup()`, `efika_show_cpuinfo()`, `efika_suspend_prepare()`, `efika_setup_arch()`, and `efika_probe()`.

## Control Flow
Probe checks the root node `model`, adjusts DMA mode globals, and installs `pm_power_off = rtas_power_off`. Setup initializes RTAS, maps common MPC52xx devices, installs suspend hooks when PM is enabled, and announces progress. PCI discovery walks the root children to find the PCI node, allocates a host bridge, binds RTAS PCI ops, and populates OF ranges.

## Dependencies
Depends on RTAS firmware services, OF tree traversal, MPC52xx common helpers, optional PM support, and generic PCI controller helpers.

## Integration Points
Integrates with `mpc52xx_map_common_devices()`, `mpc52xx_pm_init()`, and machine-level RTAS restart/halt/RTC hooks. It supplies its own `discover_phbs` implementation instead of reusing the common MPC52xx PCI setup.

## Risks
This platform assumes RTAS availability for power control and PCI access. Failure to locate or parse the PCI bridge node leaves PCI unavailable. Probe logic depends on a literal root-node model string.

## Test/Build Signals
Build signals include linkage against RTAS and PCI helpers. Runtime indicators are the model match, `show_cpuinfo` output, progress banner, and successful RTAS-based PCI bridge registration.
