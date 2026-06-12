# Research: sources/linux/drivers/phy/phy-snps-eusb2.c

## Purpose
This file implements a Synopsys eUSB2 high-speed PHY driver with Qualcomm SM8550 and Samsung Exynos2200 variants. It handles regulators, clocks, optional reset, optional external repeater PHY, reference-clock programming, variant-specific register sequences, and mode forwarding to the repeater.

## Important APIs/Data Structures
`struct snps_eusb2_hsphy` stores the generic PHY, MMIO base, reference clock, bulk clocks, reset control, two regulators, current mode, optional repeater PHY, and variant data. `struct snps_eusb2_phy_drvdata` selects the variant init callback and clock-name list. `struct snps_eusb2_ref_clk` maps reference rates to FSEL and PLL divider fields. PHY ops are init, exit, and set_mode.

## Control Flow
Probe chooses match data, maps registers, gets optional reset, bulk clocks, finds the `ref` clock, gets `vdd` and `vdda12`, obtains an optional repeater PHY from OF, creates the generic PHY, and registers a simple provider. Init enables regulators, initializes the repeater, enables clocks, asserts/deasserts reset with delays, then runs either Exynos or Qualcomm init. Exynos init resets PHY/UTMI, enables repeater mode, programs reference clock, clears IDDQ, and enables the PHY. Qualcomm init enables overrides, programs FSEL/PLL fields, default tuning, suspend controls, SIDDQ/POR transitions, and releases overrides. Exit disables clocks and regulators and exits the repeater. `set_mode` stores the mode and forwards it to the repeater.

## Dependencies
The file depends on MMIO, clk bulk APIs, reset controls, regulators, polling/delay helpers, optional generic PHY consumers, platform devices, and OF match data.

## Integration Points
It matches `qcom,sm8550-snps-eusb2-phy` and `samsung,exynos2200-eusb2-phy`. The optional repeater connects this PHY to PMIC redriver drivers such as Qualcomm eUSB2 repeater through generic PHY APIs.

## Risks
Unsupported reference-clock rates fail init. Cleanup ordering is important because repeater init, clocks, reset, and regulators are staged. Some register constants are variant-specific but share generic names, so adding variants risks incorrect bitfield reuse.

## Test/Build Signals
Build signal is successful compile with generic PHY, clk, reset, and regulator APIs. Runtime signals include valid reference-clock rate detection, successful repeater init, reset deassertion, and USB link operation after variant-specific initialization.
