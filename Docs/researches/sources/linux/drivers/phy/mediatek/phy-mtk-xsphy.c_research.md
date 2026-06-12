# Research: sources/linux/drivers/phy/mediatek/phy-mtk-xsphy.c

## Purpose
`phy-mtk-xsphy.c` implements the MediaTek USB3.1 Gen2 XS-PHY provider. It manages child PHY instances that can be used as USB2, USB3, PCIe, or SGMII lanes, with USB2 slew-rate calibration, USB2/USB3 tuning properties, optional type switching through syscon, and a generic PHY interface.

## Important APIs and Data Structures
- `struct xsphy_instance` stores one child PHY, mapped port registers, its reference clock, index, type, optional type-switch regmap fields, efuse/tuning values, and USB2 eye diagram settings.
- `struct mtk_xsphy` stores the parent device, optional shared U3 global register base, child PHY array, and slew calibration parameters.
- USB2 helpers include `u2_phy_slew_rate_calibrate()`, `u2_phy_instance_init()`, `u2_phy_instance_power_on()`, `u2_phy_instance_power_off()`, and `u2_phy_instance_set_mode()`.
- Property helpers are `phy_parse_property()`, `u2_phy_props_set()`, and `u3_phy_props_set()`.
- Generic PHY operations are `mtk_phy_init()`, `mtk_phy_exit()`, `mtk_phy_power_on()`, `mtk_phy_power_off()`, and `mtk_phy_set_mode()`.
- `mtk_phy_xlate()` resolves the child instance and assigns the requested PHY type from the single phandle argument.

## Control Flow
- Probe allocates the controller, counts child nodes, optionally maps the shared global U3 register resource, initializes default slew calibration values, applies parent DT overrides, then creates one child PHY per child node.
- Each child gets its own register resource, `ref` clock, driver data, and optional `mediatek,syscon-type` regmap tuple.
- A client phandle translation must provide one type cell. `mtk_phy_xlate()` finds the child, validates USB2/USB3/PCIe/SGMII type, parses type-specific tuning properties, applies the type switch if present, and returns the PHY.
- `mtk_phy_init()` enables the child reference clock, then dispatches by type. USB2 disables BC1.1 path, enables interrupt path, and applies eye/efuse values. USB3 applies global bias and lane impedance values. PCIe and SGMII only rely on type switching.
- USB2 power-on asserts VBUS/AVALID, clears session end, and calibrates slew rate unless a fixed eye source is present. Power-off clears VBUS/AVALID and sets session end.
- USB2 set-mode manipulates IDDIG force/value bits for device, host, and OTG behavior.

## Dependencies
- Kernel frameworks visible from includes: generic PHY, platform driver, OF address parsing, clock framework, syscon/regmap, MMIO polling, delay helpers, and module support.
- `dt-bindings/phy/phy.h` provides the PHY type constants used in phandle arguments.
- Register access helpers are included from `phy-mtk-io.h`.

## Integration Points
- Device tree clients select the lane and protocol using a single phandle argument such as USB2, USB3, PCIe, or SGMII.
- Optional `mediatek,syscon-type` wires a child lane to a shared protocol mux register.
- Parent properties `mediatek,src-ref-clk-mhz` and `mediatek,src-coef` tune slew calibration; child properties provide efuse and eye settings.
- USB controllers use the generic PHY power and mode operations. USB3/PCIe/SGMII clients mostly depend on initialization and type switch behavior in this file.

## Risks
- `glb_base` is optional at probe but `u3_phy_props_set()` uses it when USB3 efuse-intr is supplied. A DT that exposes USB3 tuning without the shared resource can cause invalid MMIO access.
- Type is assigned during xlate, so incorrect phandle type usage changes instance behavior before init.
- Slew calibration ignores `readl_poll_timeout()` failure and falls back only when the measured value is zero.
- Tuning properties use zero as the "not set" value, preventing explicit zero-valued overrides.
- Type switching relies on syscon arguments and a four-bit lane selector; incorrect DT can route protocols incorrectly.

## Test and Build Signals
- Compile coverage needs generic PHY, OF address helpers, clocks, regmap/syscon, MMIO polling, and module support.
- Probe tests should cover no global resource, global resource present, missing child resource, missing `ref` clock, and optional syscon-type parsing.
- Runtime tests should cover USB2 init/power/mode/calibration, USB3 efuse tuning with global registers, and PCIe/SGMII type-switch-only paths.
- Hardware signals include stable USB2 high-speed operation after calibration, correct host/device OTG ID behavior, and correct lane muxing for USB3/PCIe/SGMII clients.
