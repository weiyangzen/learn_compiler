# Research: sources/linux/drivers/phy/hisilicon/phy-histb-combphy.c

## Purpose
This driver controls HiSilicon STB COMBPHY hardware that can serve PCIe, USB3, or SATA. It exposes a Generic PHY provider, selects or validates the requested mode, writes nano-PHY test registers, manages clocks/resets, and supports fixed or phandle-selected modes.

## Important APIs/Data Structures
`struct histb_combphy_mode` describes a mode's register values and whether it is fixed. `struct histb_combphy_priv` stores the device, MMIO base, clock, reset, regmap/syscon state, selected mode, and PHY. `histb_combphy_ops` implements init and exit. `nano_register_write()` programs the PHY's test address/data/write fields through `COMBPHY_CFG_REG`.

## Control Flow
Probe maps registers, obtains clocks/resets and mode data, creates one Generic PHY, and registers a custom xlate. Xlate accepts a requested mode argument unless the hardware/mode data is fixed, validates PCIe/USB3/SATA mode values, stores the selected mode, and returns the PHY. Init enables the clock, deasserts reset, sets bypass/clock-output fields, writes mode-specific nano-register values, and enables the chosen mode. Exit disables the mode, asserts reset, and disables the clock.

## Dependencies
The driver depends on Generic PHY, syscon/regmap, clocks, reset controller APIs, OF phandle arguments, and MMIO access. It is selected by `PHY_HISTB_COMBPHY`.

## Integration Points
PCIe, USB3, or SATA controller nodes request the COMBPHY with a mode argument unless the compatible data fixes the mode. Device tree resources provide the register block, clock, reset, and optional syscon fields used for mode control.

## Risks
Mode selection is shared global state for a single PHY instance; conflicting consumers cannot use different modes concurrently. Invalid phandle arguments return errors, but consumers must handle them. The nano-register programming has no readback validation. Fixed-mode detection must match compatible data or xlate may allow impossible configurations.

## Test/Build Signals
Build coverage is via `CONFIG_PHY_HISTB_COMBPHY`. Runtime signals include successful xlate for the intended mode, clock/reset sequencing without errors, and controller-specific link/attach success for PCIe, USB3, or SATA.
