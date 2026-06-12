# Research: sources/linux/drivers/usb/mtu3/mtu3_host.c

## Purpose
This file implements host-mode glue for MTU3, including host port power/control, xHCI child creation, and optional IP-sleep wakeup configuration.

## Important APIs and Data Structures
It defines wakeup glue register versions in `enum ssusb_uwk_vers` and uses `struct ssusb_mtk` fields for port counts, disable masks, wake syscon, wake version, and IPPC base. Public helpers include `ssusb_wakeup_of_property_parse()`, `ssusb_wakeup_set()`, `ssusb_host_init()`, `ssusb_host_exit()`, `ssusb_host_suspend()`, and `ssusb_host_resume()`.

## Control Flow
Wakeup parsing checks `wakeup-source`, reads `mediatek,syscon-wakeup`, and stores regmap/version data. Host setup reads xHCI port counts, powers on host IP and enabled U2/U3 ports, forces host mode, enables VBUS for OTG port0, and populates child platform devices from devicetree. Suspend powers down host ports and IP; resume powers them back up, optionally skipping port0 during device-mode OTG operation.

## Dependencies
The file depends on OF platform population, syscon/regmap, clocks through surrounding platform code, regulators via dual-role VBUS helper, and MTU3 IPPC register definitions.

## Integration Points
`mtu3_plat.c` invokes host init/exit and suspend/resume. xHCI integration is via `of_platform_populate()` child devices and Kconfig-selected `USB_XHCI_MTK`. Dual-role mode uses `ssusb_set_force_mode()` and `ssusb_set_vbus()` from `mtu3_dr.c`.

## Risks
Port disable masks and OTG port0 handling must align with platform wiring. Wakeup register programming varies by SoC revision; unsupported `uwk_vers` silently does nothing. Host setup assumes child xHCI nodes are correctly described under the MTU3 node.

## Test and Build Signals
Runtime signals include detected U2/U3 host port counts, stable host clocks, successful xHCI child device creation, VBUS enable in host mode, host traffic through xHCI, suspend/resume preserving or restoring port power, and wakeup-source behavior when configured.
