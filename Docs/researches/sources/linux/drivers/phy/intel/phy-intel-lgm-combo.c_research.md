# Research: sources/linux/drivers/phy/intel/phy-intel-lgm-combo.c

## Purpose
This driver manages Intel Lightning Mountain ComboPHY blocks that can provide PCIe, XPCS/RXAUI, or SATA PHYs. It supports single-lane and dual-lane aggregation, controls shared and per-lane resets/clocks, configures ComboPHY mode registers, gates individual PHY cores, handles PCIe pad reference clocks, and runs XPCS RX adaptation calibration.

## Important APIs/Data Structures
`struct intel_combo_phy` stores shared resources: clocks, app/core MMIO bases, syscfg and hsiocfg regmaps, ComboPHY IDs, resets, mode, aggregation state, init count, lock, and two `intel_cbphy_iphy` lanes. `struct intel_cbphy_iphy` stores per-lane PHY, parent, app reset, and ID. Enums describe PHY mode (`PHY_PCIE_MODE`, `PHY_XPCS_MODE`, `PHY_SATA_MODE`), hardware combo mode, and aggregation mode. `intel_cbphy_ops` implements init, exit, and calibrate.

## Control Flow
Probe parses firmware properties: core clock, shared/per-lane resets, named `app` and `core` MMIO resources, `intel,syscfg` and `intel,hsio` regmap references with IDs, `intel,phy-mode`, and optional `intel,aggregation`. It creates one or two PHY instances depending on aggregation and registers a custom xlate. Init takes the shared mutex, powers on the selected lane and, in dual-lane mode, lane 1 too; the first init enables the core clock, sets rate, cycles resets, and writes ComboPHY mode. PCIe init also enables pad refclk. Exit decrements init count, disables PCIe refclk, powers off lanes, and when the count reaches zero disables the core clock and asserts resets. Calibrate triggers XPCS RX adaptation and polls for ACK.

## Dependencies
The driver depends on Generic PHY, reset controls, clock framework, regmap, firmware node references, OF phandle translation, MMIO access, and PHY type constants. It is selected by `PHY_INTEL_LGM_COMBO` and matches `intel,combo-phy` and `intel,combophy-lgm`.

## Integration Points
PCIe, SATA, or Ethernet/XPCS consumers request lane 0 or 1 through the PHY provider. Device tree properties select the underlying mode and aggregation, while syscfg/hsiocfg regmaps provide shared SoC control registers. XPCS consumers can call `phy_calibrate()` for RX adaptation.

## Risks
`intel_cbphy_exit()` decrements `init_cnt` before all error checks, so unbalanced exits can underflow shared state. SATA dual-lane mode is rejected, but this is detected only after parsing mode/aggregation. In dual-lane mode, xlate rejects direct lane 1 consumers and lane 0 operations implicitly operate both lanes; consumers must understand that abstraction. Error paths in init may leave partially enabled clocks or resets if failure occurs after some lane operations.

## Test/Build Signals
Build coverage is via `CONFIG_PHY_INTEL_LGM_COMBO`. Runtime signals include successful fwnode regmap resolution, correct mode register writes for PCIe/XPCS/SATA, balanced init/exit counts across multiple consumers, PCIe refclk pad enable/disable, and successful XPCS RX adaptation polling when calibrate is used.
