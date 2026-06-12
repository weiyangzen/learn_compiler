# Research: sources/linux/drivers/phy/ingenic/phy-ingenic-usb.c

## Purpose
This driver provides USB PHY control for several Ingenic JZ and X-series SoCs. It programs USBPCR/USBRDT/USBPCR1 registers, controls VBUS/ID behavior, applies SoC-specific tuning, and exposes mode switching between host, device, and OTG through Generic PHY.

## Important APIs/Data Structures
`struct ingenic_soc_info` carries an SoC-specific initialization callback. `struct ingenic_usb_phy` stores the mapped registers, PHY, clock, and SoC info. `ingenic_usb_phy_ops` implements init, exit, power on/off, and set_mode. Per-SoC init functions (`jz4770_usb_phy_init()`, `jz4775_usb_phy_init()`, `jz4780_usb_phy_init()`, `x1000_usb_phy_init()`, `x1830_usb_phy_init()`, `x2000_usb_phy_init()`) program generation-specific tuning fields.

## Control Flow
Probe maps registers, gets the PHY clock, selects SoC data from the OF match table, creates the PHY, and registers a simple provider. Init enables the clock, sets common USBPCR values, calls the SoC-specific init callback, and releases reset/powerdown bits. Power-on clears SIDDQ or port reset as required; power-off powers down the PHY. Set-mode updates ID/VBUS override and OTG-disable fields to represent host, device, or OTG operation.

## Dependencies
The driver depends on Generic PHY, clock APIs, MMIO accessors, OF match data, bitfield helpers, and USB mode constants. It is selected by `PHY_INGENIC_USB`.

## Integration Points
Ingenic USB controller drivers consume this PHY through `of_phy_simple_xlate` and call `phy_set_mode()` to reflect role changes. Device tree compatible strings select the correct SoC tuning callback.

## Risks
Register fields overlap across SoC generations, so the selected compatible string must match the hardware. Role switching relies on correct controller coordination; forcing VBUS/ID bits incorrectly can break OTG behavior. Timing is mostly fixed-delay/register-write based with limited hardware readiness polling.

## Test/Build Signals
Build coverage is via `CONFIG_PHY_INGENIC_USB`. Runtime signals include successful clock enable, correct role behavior in host/device/OTG modes, USB attach/detach stability, and no regression across all supported compatible strings.
