# Research: sources/linux/drivers/phy/renesas/Kconfig

## Purpose
This Kconfig file declares Renesas PHY driver options for Ethernet SERDES, R-Car Gen2 USB PHY, R-Car Gen3 PCIe PHY, R-Car Gen3 USB2/USB3 PHYs, and RZ/G3E USB3 PHY.

## Important APIs/Data Structures
- `PHY_R8A779F0_ETHERNET_SERDES` enables the R-Car S4-8 Ethernet SERDES driver.
- `PHY_RCAR_GEN2` enables the R-Car generation 2 USB PHY driver.
- `PHY_RCAR_GEN3_PCIE` enables the R-Car generation 3 PCIe PHY driver.
- `PHY_RCAR_GEN3_USB2`, `PHY_RCAR_GEN3_USB3`, and `PHY_RZ_G3E_USB3` enable other Renesas USB PHY drivers.
- Each option selects `GENERIC_PHY`; USB2 additionally selects `MULTIPLEXER` and `USB_COMMON`.

## Control Flow
There is no runtime control flow. Kconfig dependencies decide which drivers can be selected, and the directory Makefile maps enabled symbols to object files.

## Dependencies
- Most options depend on `ARCH_RENESAS`; some also allow `COMPILE_TEST`.
- `PHY_RCAR_GEN3_USB2` depends on `EXTCON || !EXTCON`, `USB_SUPPORT`, and `REGULATOR`.
- These symbols integrate with Renesas platform device-tree based driver probing.

## Integration Points
- The Makefile builds `phy-rcar-gen2.o` for `PHY_RCAR_GEN2` and `phy-rcar-gen3-pcie.o` for `PHY_RCAR_GEN3_PCIE`, among others.
- The Kconfig comment requests alphabetic sorting of config names.

## Risks
- `PHY_RCAR_GEN2` and `PHY_RCAR_GEN3_PCIE` do not allow `COMPILE_TEST`, reducing cross-architecture compile coverage compared with some neighboring options.
- Dependencies do not encode all runtime DT requirements such as clocks or MMIO resources.

## Test/Build Signals
- Build signal: each enabled symbol should map to the corresponding object in the Makefile.
- Configuration signal: Renesas-only options should appear only when `ARCH_RENESAS` is enabled.
- Compile-test signal: options with `COMPILE_TEST` should build on non-Renesas architectures.
