# Research: sources/linux/drivers/pinctrl/tegra/pinctrl-tegra-xusb.c

## Purpose
This file implements the legacy Tegra124 XUSB pad controller as both a pinctrl provider for XUSB lanes and a generic PHY provider for PCIe and SATA PHYs. It controls lane muxing, the lane `iddq` power-isolation setting, pad clamp sequencing, PLL power-on/off, and reset assertion/deassertion.

## Important APIs/Data Structures
Core data structures are `struct tegra_xusb_padctl`, `struct tegra_xusb_padctl_soc`, `struct tegra_xusb_padctl_lane`, and `struct tegra_xusb_padctl_function`. The Tegra124 static tables define lane pins, function-to-group lists, per-lane mux bitfields, and `iddq` bit positions.

Pinctrl operation tables are `tegra_xusb_padctl_pinctrl_ops`, `tegra_xusb_padctl_pinmux_ops`, and `tegra_xusb_padctl_pinconf_ops`. PHY operation tables are `pcie_phy_ops` and `sata_phy_ops`.

Public exported entry points are `tegra_xusb_padctl_legacy_probe()` and `tegra_xusb_padctl_legacy_remove()`.

## Control Flow
`tegra_xusb_padctl_legacy_probe()` allocates the controller, matches the Tegra124 SoC data, maps MMIO, gets and deasserts reset, registers a pinctrl device, creates PCIe and SATA PHYs, and registers an OF PHY provider using `tegra_xusb_padctl_xlate()`.

Device tree pinctrl parsing walks child nodes and accepts `nvidia,function`, `nvidia,lanes`, and `nvidia,iddq`. The parser emits mux maps and optional config maps using pinctrl utility helpers.

Mux setting validates that the requested function is legal for the lane, then writes the function index into the lane's bitfield. Pinconf get/set only handles `TEGRA_XUSB_PADCTL_IDDQ`; lanes with `iddq == 0` reject that config.

PHY init/exit reference-count the shared pad clamp state through `tegra_xusb_padctl_enable()` and `tegra_xusb_padctl_disable()`. PCIe and SATA power-on sequences program their PLL/control registers and poll lock bits with a 50 ms timeout.

## Dependencies
This file depends on Linux MMIO, reset, module, OF, platform device, pinctrl, pinmux, pinconf, generic PHY, delays, mutexes, and pinctrl utility helpers.

It uses `dt-bindings/pinctrl/pinctrl-tegra-xusb.h` for PHY indexes such as `TEGRA_XUSB_PADCTL_PCIE` and `TEGRA_XUSB_PADCTL_SATA`.

## Integration Points
The compatible string is `nvidia,tegra124-xusb-padctl` in the local match table used by the legacy probe path. Pinctrl consumers configure lanes with `nvidia,lanes` and `nvidia,function`. PHY consumers resolve phandles through `tegra_xusb_padctl_xlate()`.

The functions are exported because another Tegra XUSB padctl driver path can call this legacy implementation for Tegra124 compatibility.

## Risks
The file contains low-level PLL and clamp sequencing; incorrect bit operations can prevent PCIe/SATA PHY lock or leave pads clamped. The SATA power-off path uses broad bitwise OR with complemented masks on the misc pad register, which is a sensitive pattern because it sets many bits, not only the named ones.

`iddq == 0` is used as "unsupported", so lane bit 0 cannot be represented as a valid IDDQ bit in the current table scheme.

The legacy probe manually uses its own OF match table rather than `of_device_get_match_data()`, so match-table divergence from newer drivers is an integration risk.

Pinconf maps share dynamically allocated config arrays through pinctrl-utils ownership. Parser errors must unwind cleanly to avoid leaked or partial maps.

## Test/Build Signals
Build signals include successful compilation when `CONFIG_PINCTRL_TEGRA_XUSB` is enabled and exported symbols resolving for legacy users.

Runtime signals include successful reset deassertion, pinctrl registration, creation of both PHYs, OF PHY provider registration, valid mux changes for every Tegra124 lane, and PCIe/SATA PLL lock before timeout during PHY power-on.
