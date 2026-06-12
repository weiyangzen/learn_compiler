# Research: sources/linux/drivers/usb/phy/Kconfig

## Purpose
This file defines Kconfig entries for legacy USB physical layer drivers under `drivers/usb/phy`. It selects shared support and exposes platform-specific PHY/transceiver drivers such as AB8500, Freescale OTG, AM335x, GPIO VBUS, Tahvo, ISP1301, MXS, Tegra, ULPI, and Keystone.

## Important APIs/Data Structures
The important symbols are `USB_PHY`, `AB8500_USB`, `FSL_USB2_OTG`, `KEYSTONE_USB_PHY`, `NOP_USB_XCEIV`, `AM335X_CONTROL_USB`, `AM335X_PHY_USB`, `USB_GPIO_VBUS`, `OMAP_OTG`, `TAHVO_USB`, `TAHVO_USB_HOST_BY_DEFAULT`, `USB_ISP1301`, `USB_MXS_PHY`, `USB_TEGRA_PHY`, `USB_ULPI`, and `USB_ULPI_VIEWPORT`.

## Control Flow
Kconfig has declarative dependency flow. Selecting concrete drivers can select `USB_PHY`, `USB_COMMON`, `AM335X_CONTROL_USB`, `STMP_DEVICE`, or ULPI helpers. Dependencies restrict impossible combinations, including built-in vs module interactions with gadget support.

## Dependencies
The file depends on architecture, MFD, I2C, OF, MUSB, EHCI/FSL, OTG FSM, EXTCON, GPIOLIB, and COMPILE_TEST symbols to gate driver availability.

## Integration Points
The symbols map directly to object selection in `drivers/usb/phy/Makefile`. They also determine whether platform and PHY drivers in this subset are compiled and whether shared helpers such as `phy.o` and ULPI viewport code are present.

## Risks
Dependency mistakes can create invalid link combinations, especially for legacy `usb_phy` users that cannot be built-in when gadget dependencies are modular. Hidden `AM335X_CONTROL_USB` is selected by the AM335x PHY driver and must be built with it.

## Test/Build Signals
Build validation is configuration-driven: enabling each symbol should select the right object and satisfy dependencies. `COMPILE_TEST` paths provide broader compile coverage for Keystone, AM335x, GPIO VBUS, and ULPI-like drivers.
