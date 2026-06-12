# Research: sources/linux/drivers/phy/intel/phy-intel-lgm-emmc.c

## Purpose
This driver controls the Intel Lightning Mountain eMMC PHY through a syscon register block. It sets drive impedance and tap delay fields, powers CALIO analog logic, selects DLL frequency from the eMMC clock rate, enables DLL, and polls calibration and DLL-ready status.

## Important APIs/Data Structures
`struct intel_emmc_phy` stores the syscon regmap and optional eMMC clock acquired during init. `intel_emmc_phy_ops` implements init, exit, power on, and power off. Register macros define `EMMC_PHYCTRL0/1/2` and `EMMC_PHYSTAT` fields for drive type, output tap delay, PDB, ENDLL, FRQSEL, CALDONE, and DLLRDY.

## Control Flow
Probe finds the `intel,syscon` regmap phandle, creates a Generic PHY, and registers a simple provider. Init obtains optional `emmcclk` late to avoid circular dependency with the SDHCI clock provider. Power-on programs 50-ohm drive, disables output tap delay enable, sets tap selection 4, then powers the PHY: PDB low, compute `FRQSEL` from clock rate/50 MHz quotient, delay, PDB high, poll calibration done, program DLL frequency, enable DLL, and poll DLL ready. Power-off drives PDB low and returns. Exit releases the optional clock.

## Dependencies
The driver depends on Generic PHY, syscon/regmap, clock APIs, OF phandle lookup, and polling helpers. It is selected by `PHY_INTEL_LGM_EMMC` and uses compatible string `intel,lgm-emmc-phy`.

## Integration Points
The eMMC/SDHCI controller consumes the PHY and provides the clock context used to tune DLL frequency. Device tree must include an `intel,syscon` phandle to the chiptop/syscfg register block.

## Risks
Late clock acquisition makes init ordering important. Unsupported clock rates are warned but still clamped to the nearest defined `FRQSEL`. Power-off only clears PDB and does not explicitly clear ENDLL. If the clock rate changes after power-on, DLL frequency is not automatically reprogrammed by this driver.

## Test/Build Signals
Build coverage is via `CONFIG_PHY_INTEL_LGM_EMMC`. Runtime signals include successful syscon lookup, optional clock acquisition, `CALDONE` within 50 us, `DLLRDY` within 50 ms, and stable eMMC transfers at the rates selected by the controller.
