# Research: sources/linux/drivers/phy/ralink/phy-ralink-usb.c

## Purpose
This file implements the Ralink/MediaTek USB PHY driver for RT3352, MT7620, MT7628, and MT7688-family SoCs. It controls syscon clock bits, host/device resets, USB host mode selection, and optional MT7628-specific PHY register initialization.

## Important APIs/Data Structures
- `struct ralink_usb_phy` stores host/device reset controls, clock enable mask, generic PHY, optional MMIO base, and sysctl regmap.
- `ralink_usb_phy_init()` writes the MT7628/MT7688 USB2 PHY analog/digital register sequence.
- PHY ops are `ralink_usb_phy_power_on` and `ralink_usb_phy_power_off`.
- OF match data stores the syscon clock enable mask for each compatible.

## Control Flow
Probe allocates state, reads the clock mask from match data, looks up the `ralink,sysctl` syscon, optionally maps PHY registers for `mediatek,mt7628-usbphy`, gets `host` and `device` resets, creates the PHY, attaches driver data, and registers the provider.

Power-on enables the PHY clock bits in `CLKCFG1`, selects USB0 host mode in `SYSCFG1`, deasserts host and device resets, waits 10 ms, runs the optional PHY init sequence, and logs wake/UTMI status from `USB_PHY_CFG`. Power-off clears the clock bits and asserts resets.

## Dependencies
- Linux platform, generic PHY, regmap/syscon, reset, MMIO, delay, and OF APIs.
- Device-tree compatibles: `ralink,rt3352-usbphy`, `mediatek,mt7620-usbphy`, and `mediatek,mt7628-usbphy`.
- DT must supply `ralink,sysctl`, reset controls named `host` and `device`, and for MT7628 an MMIO resource.

## Integration Points
- USB host controllers consume the PHY through `of_phy_simple_xlate`.
- Syscon integration lets the driver update SoC-level clock and host-mode registers.
- MT7628/MT7688-specific init is gated by compatible string.

## Risks
- Reset control return values in power-on/off are ignored, so reset failures may not propagate.
- The driver forces host mode unconditionally.
- The MT7628 initialization sequence is raw magic values without status polling.
- Power-on logs status at info level every time, which can be noisy on repeated power cycles.

## Test/Build Signals
- Build signal: `CONFIG_PHY_RALINK_USB` should build this object and select `MFD_SYSCON`.
- Probe signal: syscon and both resets must resolve; MT7628 MMIO must map.
- Runtime signal: power-on should set clock and host-mode bits, deassert resets, and report UTMI width.
- USB signal: host ports should enumerate devices after the 10 ms reset delay and optional PHY init.
