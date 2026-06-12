# Research: sources/linux/include/linux/phy/tegra/xusb.h

## Purpose
`tegra/xusb.h` declares NVIDIA Tegra XUSB pad controller and PHY helper APIs used by Tegra USB host/device drivers and XUSB PHY drivers.

## Important APIs/Data Structures
- `tegra_xusb_padctl_get()` and `tegra_xusb_padctl_put()` acquire/release a pad controller handle.
- USB3 helpers save context, set LFPS detection, and query companion ports.
- HSIC/UTMI helpers control idle state, pad power, and UTMI port reset.
- Wake/sleepwalk helpers enable or disable PHY sleepwalk and wake detection, and query remote wake status.
- `tegra_xusb_padctl_set_vbus_override()` controls VBUS override behavior.

## Control Flow
Consumers obtain a `struct tegra_xusb_padctl *`, perform port or PHY operations during controller initialization, suspend, resume, wake handling, or role changes, then release the handle. PHY-level helpers take `struct phy *` for specific UTMI/XUSB PHY instances.

## Dependencies
The header forward-declares `struct tegra_xusb_padctl`, `struct device`, `struct phy`, and `enum usb_device_speed`, relying on implementations in Tegra XUSB padctl/PHY drivers.

## Integration Points
It connects Tegra USB controllers, XUSB pad control, generic PHY objects, USB3 companion-port mapping, low-power sleepwalk, and remote wake support.

## Risks
Port numbers and PHY handles must match the padctl topology. Wake and LFPS detection changes are power-management sensitive; incorrect sequencing can break resume or USB3 link detection. The header exposes no stubs, so users must depend on the Tegra implementation being built when referenced.

## Test/Build Signals
Build signals include Tegra XUSB controller and PHY drivers. Runtime signals include USB2/USB3 enumeration, companion mapping correctness, suspend/resume with remote wake, LFPS detection, and UTMI reset behavior.
