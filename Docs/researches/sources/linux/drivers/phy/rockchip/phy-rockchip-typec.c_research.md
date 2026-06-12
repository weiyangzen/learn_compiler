# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-typec.c

## Purpose

This file implements the RK3399 Rockchip USB Type-C PHY driver. The hardware supports USB3 only, DP only, and USB3 plus DP operation, with normal or flipped Type-C orientation determined from extcon properties.

The driver creates separate child PHYs for `dp-port` and `usb3-port`, but coordinates them through one shared PHY state machine and mutex.

## Important APIs/Data Structures

- `struct usb3phy_reg` describes GRF register offset, enable bit, and write-enable bit.
- `struct rockchip_usb3phy_port_cfg` stores per-port GRF fields for connector direction, USB3-to-USB2 fallback, external PSM clock, pipe status, host disable/port control, and DP selection.
- `struct rockchip_typec_phy` stores MMIO base, extcon, GRF regmap, clocks, resets, selected port config, mutex, flip flag, and active mode bitmask.
- `struct phy_reg` plus `usb3_pll_cfg[]` and `dp_pll_cfg[]` provide register/value programming tables for PLL setup.
- `rockchip_usb3_phy_ops` and `rockchip_dp_phy_ops` expose `.power_on` and `.power_off` for the two child PHYs.

## Control Flow

Probe maps MMIO, selects the port config by matching the resource base address against the RK3399 table, parses GRF/clocks/resets, asserts resets and selects external PSM in `typec_phy_pre_init()`, obtains an optional extcon phandle, enables runtime PM, creates PHYs for available `dp-port` and `usb3-port` child nodes, and registers a simple OF PHY provider.

`tcphy_get_mode()` reads extcon states and properties to determine USB device, USB host, DP, superspeed, and polarity state. Without extcon, it defaults to DFP USB mode.

`tcphy_phy_init()` enables clocks, deasserts the Type-C reset, programs orientation and AUX polarity, configures the 24 MHz common clock, selects USB3/DP PLLs and lane assignments depending on mode and flip orientation, enters DP A2, deasserts UPHY reset, waits for PMA common ready, and deasserts pipe reset. `tcphy_phy_deinit()` reverses resets and clocks.

USB3 power-on handles DP-only fallback by forcing USB2-only, initializes the PHY on first use, waits for pipe status, then enables USB3 host routing. DP power-on requires DP mode, reinitializes the PHY for four-lane DP-only when needed, selects DP in GRF, waits for DP A2, calibrates AUX, enters A0, and records DP active state.

## Dependencies

The driver depends on extcon state/properties, Linux PHY core, platform driver APIs, clock provider headers, reset controls, GRF syscon regmap, MMIO IO helpers, polling helpers, and OF child-node enumeration.

Required DT resources include MMIO, `rockchip,grf`, clocks named `tcpdcore` and `tcpdphy-ref`, resets named `uphy`, `uphy-pipe`, and `uphy-tcphy`, and child nodes named `dp-port` and/or `usb3-port`. The extcon phandle is optional only when default DFP USB behavior is acceptable.

## Integration Points

The OF compatible is `rockchip,rk3399-typec-phy`. Child node names determine which PHY interfaces are created. Extcon properties `EXTCON_PROP_USB_SS` and `EXTCON_PROP_USB_TYPEC_POLARITY` drive superspeed and orientation decisions.

The driver integrates with USB3 and DP controller consumers through separate PHY handles while sharing PLLs, resets, and mode state internally. GRF fields provide connector direction, USB2 fallback, host routing, and DP selection.

## Risks

Mode transitions are shared between two PHY consumers and depend on correct mutex-protected `tcphy->mode` bit updates. DP-only operation can force USB3 into USB2-only routing, so incorrect extcon superspeed state changes visible behavior.

The code defaults to DFP USB if extcon is absent, which is useful for simple systems but wrong for dynamic Type-C role/orientation handling. Pipe-ready and DP-mode polling failures deinitialize only when no mode remains active. Lane assignment is hard-coded for RK3399 pin assignments and flip state, so DT/resource mismatches can produce incorrect routing.

## Test/Build Signals

Build signals are `module_platform_driver(rockchip_typec_phy_driver)`, `MODULE_DEVICE_TABLE(of, rockchip_typec_phy_dt_ids)`, and `MODULE_LICENSE("GPL v2")`.

Runtime diagnostics include missing GRF, clocks, resets, invalid/missing extcon, unmatched port config, failed PHY creation/provider registration, failed clock enables, PMA ready timeout, pipe ready timeout, and failures waiting for DP A2/A0 state.
