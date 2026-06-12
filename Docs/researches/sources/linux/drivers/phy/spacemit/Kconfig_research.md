# Research: sources/linux/drivers/phy/spacemit/Kconfig

## Purpose
This Kconfig file exposes SpacemiT K1 PHY support for the PCIe/USB3 combo PHY and the USB2 PHY.

## Important APIs/Data Structures
The symbols are `PHY_SPACEMIT_K1_PCIE` and `PHY_SPACEMIT_K1_USB2`. Both are tristate, select `GENERIC_PHY`, require common clock support, and are gated by `ARCH_SPACEMIT || COMPILE_TEST` plus OF or MMIO-related dependencies.

## Control Flow
There is no runtime flow. Kconfig selection controls whether the adjacent Makefile builds `phy-k1-pcie.o` and/or `phy-k1-usb2.o`. The PCIe option defaults to `ARCH_SPACEMIT`.

## Dependencies
The PCIe/combo driver depends on `COMMON_CLK`, `HAS_IOMEM`, and `OF`. The USB2 driver depends on `COMMON_CLK`, `USB_COMMON`, and OF.

## Integration Points
The options integrate with K1 PCIe, USB3, USB2, UDC, EHCI, OTG, and XHCI controller nodes that consume these generic PHY providers.

## Risks
The PCIe option default can add a relatively complex combo PHY driver automatically for SpacemiT builds. USB2 requires `USB_COMMON`, so non-USB compile-test configurations may not cover it.

## Test/Build Signals
Expected object inclusion is `phy-k1-pcie.o` for `CONFIG_PHY_SPACEMIT_K1_PCIE` and `phy-k1-usb2.o` for `CONFIG_PHY_SPACEMIT_K1_USB2`.
