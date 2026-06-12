# Research: sources/linux/drivers/phy/ralink/phy-mt7621-pci.c

## Purpose
This file implements the MediaTek/Ralink MT7621 PCIe PHY driver. It configures PCIe PHY PLL/SSC settings based on XTAL clock rate, handles a revision-specific pipe reset bypass quirk, and exposes the PHY through the generic PHY framework.

## Important APIs/Data Structures
- `struct mt7621_pci_phy` stores device, regmap, PHY object, system XTAL clock, MMIO base, dual-port flag, and pipe-reset bypass flag.
- `mt7621_phy_rmw()` performs custom read-modify-write because `regmap_write_bits()` masking behavior was unsuitable for these registers.
- `mt7621_set_phy_for_ssc()` programs XTAL-dependent PLL and SSC registers for 20/25/40 MHz clocks.
- `mt7621_bypass_pipe_rst()` applies an E2 revision quirk.
- PHY ops are `mt7621_pci_phy_init`, `mt7621_pci_phy_exit`, `mt7621_pci_phy_power_on`, and `mt7621_pci_phy_power_off`.
- `mt7621_pcie_phy_of_xlate()` handles OF phandle arguments and sets single/dual-port behavior.

## Control Flow
Probe checks SoC revision with `soc_device_match`, maps MMIO, creates a regmap, creates the PHY, gets the system clock, attaches driver data, and registers a custom OF provider. The driver uses `builtin_platform_driver`, so it is built-in initialized when configured.

`init` optionally applies pipe reset bypass, then calls SSC/PLL setup. `power_on` clears force-enable and sets PHY enable for port 0 and optionally port 1. `power_off` disables the PHY by clearing enable and setting force-enable for the selected ports. `exit` is a no-op.

## Dependencies
- Linux platform, generic PHY, regmap MMIO, clock, OF, sys_soc, bitfield, and module APIs.
- Device-tree compatible: `mediatek,mt7621-pci-phy`.
- OF PHY arguments determine whether the driver treats hardware as dual-port.

## Integration Points
- PCIe controller DT nodes request this PHY through phandles using `mt7621_pcie_phy_of_xlate`.
- The system clock rate controls the selected PLL predivider and SSC programming.
- SoC revision `mt7621` `E2` triggers the pipe reset bypass sequence.

## Risks
- `mt7621_pcie_phy_of_xlate()` stores `has_dual_port` in shared driver state based on the latest consumer request, which can be surprising if multiple consumers use different args.
- `WARN_ON(args->args[0] >= MAX_PHYS)` assumes at least one phandle arg exists; malformed DT could access missing args.
- Unsupported XTAL rates fall into the "20MHz" path rather than returning an error.
- Built-in driver style reduces module unload test coverage.

## Test/Build Signals
- Build signal: `CONFIG_PHY_MT7621_PCI` should build this file and select `REGMAP_MMIO`.
- Probe signal: MMIO, regmap, PHY creation, and system clock acquisition should succeed.
- Init signal: debug logs should identify 20/25/40 MHz XTAL path and complete SSC setup.
- Runtime signal: PCIe link training should work on E2 and non-E2 revisions, including dual-port configurations.
