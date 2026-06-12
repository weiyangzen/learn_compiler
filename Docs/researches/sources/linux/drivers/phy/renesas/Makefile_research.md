# Research: sources/linux/drivers/phy/renesas/Makefile

## Purpose
This Makefile maps Renesas PHY Kconfig symbols to driver object files.

## Important APIs/Data Structures
- Builds `r8a779f0-ether-serdes.o` for `CONFIG_PHY_R8A779F0_ETHERNET_SERDES`.
- Builds `phy-rcar-gen2.o` for `CONFIG_PHY_RCAR_GEN2`.
- Builds `phy-rcar-gen3-pcie.o` for `CONFIG_PHY_RCAR_GEN3_PCIE`.
- Builds additional USB2/USB3 objects for their respective Renesas symbols.

## Control Flow
There is no runtime control flow. kbuild evaluates each `obj-$(CONFIG_...)` entry and includes the object as built-in or module according to the config value.

## Dependencies
- Depends on symbols declared in `sources/linux/drivers/phy/renesas/Kconfig`.
- Each object has its own source-level dependencies on PHY, platform, clock, regulator, extcon, or other kernel APIs.

## Integration Points
- Connects the Kconfig-visible Renesas PHY drivers to the parent kernel build.
- The listed files in this work item specifically use the `PHY_RCAR_GEN2` and `PHY_RCAR_GEN3_PCIE` entries.

## Risks
- Symbol or object filename drift will prevent a driver from building even if Kconfig is enabled.
- The file does not enforce the Kconfig note about alphabetic sorting; maintainers must preserve ordering manually.

## Test/Build Signals
- Build signal: `CONFIG_PHY_RCAR_GEN2=y/m` should build `phy-rcar-gen2.o`.
- Build signal: `CONFIG_PHY_RCAR_GEN3_PCIE=y/m` should build `phy-rcar-gen3-pcie.o`.
- Full Renesas PHY builds should include only objects whose Kconfig symbols are enabled.
