# Research: sources/linux/drivers/phy/st/Kconfig

## Purpose
This Kconfig file exposes STMicroelectronics PHY drivers for STiH407 MiPHY/picoPHY, SPEAr MIPHY, STM32MP25 COMBOPHY, and STM32 USBPHYC controllers.

## Important APIs/Data Structures
The symbols are `PHY_MIPHY28LP`, `PHY_ST_SPEAR1310_MIPHY`, `PHY_ST_SPEAR1340_MIPHY`, `PHY_STIH407_USB`, `PHY_STM32_COMBOPHY`, and `PHY_STM32_USBPHYC`. All select `GENERIC_PHY`; STM32 USBPHYC also depends on `COMMON_CLK`, and STiH407 USB depends on `RESET_CONTROLLER`.

## Control Flow
There is no runtime flow. Kconfig controls which ST PHY objects are included by the adjacent Makefile. Architecture gates restrict options to the relevant SoC families or compile-test where allowed.

## Dependencies
Dependencies encode the required SoC architecture, reset controller, and common clock support. Some older STiH407 MiPHY support is tied directly to `ARCH_STI` without `COMPILE_TEST`.

## Integration Points
These symbols feed the ST PHY Makefile and enable generic PHY providers used by SATA, PCIe, USB2, USB3, and STM32 USB host/OTG controllers.

## Risks
`PHY_MIPHY28LP` lacks a compile-test escape, reducing build coverage outside STiH407 architecture builds. Several options describe multi-protocol PHYs, so disabling one symbol can remove support for multiple controller types.

## Test/Build Signals
Expected object inclusion is one `.o` per enabled symbol: MiPHY28LP, SPEAr1310, SPEAr1340, STiH407 USB, STM32 COMBOPHY, and STM32 USBPHYC.
