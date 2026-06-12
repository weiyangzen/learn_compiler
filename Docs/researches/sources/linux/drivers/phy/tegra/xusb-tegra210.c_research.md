# Research: sources/linux/drivers/phy/tegra/xusb-tegra210.c

## Purpose

`xusb-tegra210.c` is the Tegra210-specific XUSB pad controller implementation. It supports USB2 UTMI, HSIC, PCIe UPHY, SATA UPHY, USB3 SuperSpeed mapping over PCIe/SATA lanes, PMC-backed sleepwalk for USB2 and HSIC, wake interrupt control, context save/restore, fake USB3 companion handling, and calibration from Tegra fuses.

The file exports `tegra210_xusb_padctl_soc`, which the generic driver selects for `nvidia,tegra210-xusb-padctl`.

## Important APIs And Data Structures

`struct tegra210_xusb_fuse_calibration` caches per-port high-speed current levels, high-speed termination range adjustment, and RPD control values.

`struct tegra210_xusb_padctl_context` stores `USB2_PAD_MUX`, `USB2_PORT_CAP`, `SS_PORT_MAP`, and `USB3_PAD_MUX` for noirq suspend/resume.

`struct tegra210_xusb_padctl` embeds the generic padctl, optionally stores a PMC `regmap` named `usb_sleepwalk`, and carries fuse and context state.

`tegra210_usb3_map` describes how USB3 ports map onto PCIe lanes 6, 5, 0, 3, 4 and SATA lane 0. `tegra210_usb3_lane_map()` resolves a UPHY lane back to its USB3 port number.

`tegra210_xusb_padctl_soc` lists pads for USB2, HSIC, PCIe, and SATA, exposes four USB2 ports, one HSIC port, and four USB3 ports, names the global supplies, and sets `need_fake_usb3_port` for OTG/peripheral USB2 ports without a real USB3 companion.

## Control Flow

Padctl probe allocates the Tegra210 private object, reads fuse calibration, and attempts to find the PMC node referenced by `nvidia,pmc`. If PMC is available, it obtains the `usb_sleepwalk` regmap used by PMC sleepwalk callbacks; absence is logged but not treated as fatal.

Generic probe then maps padctl registers, gets regulators and reset, creates pads and lanes, muxes lane functions, creates ports, and computes fake USB3 companions when required.

UPHY initialization is central. `tegra210_pex_uphy_enable()` and `tegra210_sata_uphy_enable()` bring up PCIe and SATA PLLs, program calibration and reference clock controls, poll calibration and lock status, enable hardware sequencing, and clear IDDQ for lanes. Deinit disables lane IDDQ and clocks. Suspend deinitializes UPHY and saves context; resume restores mux registers with IDDQ protection and reinitializes UPHY.

USB2 PHY power-on programs VBUS/ID behavior, port capability based on PHY mode, battery charger pad fields, calibrated current and termination values, RPD control, and the shared bias pad/tracking controls. It enables the port VBUS regulator and tracks shared pad enablement. `set_mode` drives VBUS and ID overrides for host, device, and OTG use.

HSIC power-on configures tracking, trims, pulls, strobe settings, and pad power bits. HSIC idle and wake operations are exposed through padctl ops and lane ops.

USB3 PHY power-on finds the matching USB3 port, maps it to the UPHY lane, configures SuperSpeed electrical registers, port map/internal bits, Gen2 LFPS detection when requested, and ELPG clamp state. Power-off reclamps and disables the map entry. USB3 port ops themselves are mostly mapping shells because most hardware work happens in the PHY path.

PMC sleepwalk functions program low-power state for USB2 and HSIC through the optional PMC regmap. Wake enable/disable and remote wake detection use padctl ELPG wake bits for USB2, HSIC, and USB3 lanes.

## Dependencies

This implementation depends on the shared Tegra XUSB core in `xusb.c` and declarations in `xusb.h`, Linux PHY, regulator, reset, clock, regmap, platform, device-tree, delay, and MMIO APIs, Tegra fuse APIs, and Tegra210 clock/PLL helper APIs from `<linux/clk/tegra.h>`.

Runtime dependencies include device-tree pad/lane/port nodes, per-port VBUS supplies, reset and PLL clock resources for PCIe/SATA pads, global supplies, and optionally a PMC provider with a `usb_sleepwalk` regmap.

## Integration Points

`tegra210_xusb_padctl_soc` is consumed by `xusb.c` through the OF match table. Generic pad and port setup invokes this file's pad probes, lane probes, lane mux ops, PHY ops, port maps, and padctl power-management ops.

USB controller integration happens through the generic exported wrappers for context, wake, sleepwalk, LFPS detection, VBUS override, UTMI port reset, and port companion lookup. Tegra210 implements several of these callbacks directly: `usb3_set_lfps_detect`, `hsic_set_idle`, `vbus_override`, and `utmi_port_reset`.

The fake USB3 companion mechanism in `xusb.c` depends on `need_fake_usb3_port` from this file, allowing OTG/peripheral USB2 ports to reserve an otherwise unused USB3 port number for controller expectations.

## Risks

PCIe and SATA UPHY sequencing has many timeout and rollback paths. PLL calibration, RCAL, lock status, reset state, hardware sequencing, and IDDQ bits must remain in the expected order or SuperSpeed/PCIe/SATA PHYs may fail intermittently.

The USB3 lane map is nontrivial and includes two possible lanes for some ports. Device-tree lane functions must match the intended hardware route, or USB3 ports can bind to the wrong UPHY lane.

PMC sleepwalk support is optional at probe time but required for real low-power wake behavior. Systems without the regmap can still probe, so wake/sleepwalk validation must cover runtime behavior rather than probe success alone.

Fake USB3 port assignment depends on disabled or absent USB3 port nodes. A device tree that enables all USB3 ports while also using OTG/peripheral USB2 without companions can make setup fail with no unused fake port.

Suspend/resume writes mux registers while toggling IDDQ around all UPHY lanes. Missing a lane op or changing pad lists can alter resume electrical state.

## Test And Build Signals

Build signals include successful compilation with `CONFIG_ARCH_TEGRA_210_SOC`, exported `tegra210_xusb_padctl_soc`, and resolved Tegra210 clock helper symbols.

Probe signals include fuse reads, optional PMC regmap discovery or a clear informational message, all required regulators and resets acquired, pad/lane registration for USB2/HSIC/PCIe/SATA, and port setup including fake companion assignment where needed.

Runtime signals include successful UPHY PLL calibration and lock polling, UTMI and HSIC PHY power cycling, correct VBUS/ID override behavior for host/device/OTG modes, USB3 ports mapping to expected lanes, LFPS detect toggling, sleepwalk and wake callbacks returning success, and noirq suspend/resume restoring mux and port state.
