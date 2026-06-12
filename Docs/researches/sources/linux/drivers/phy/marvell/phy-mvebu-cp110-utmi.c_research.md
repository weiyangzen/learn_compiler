# Research: sources/linux/drivers/phy/marvell/phy-mvebu-cp110-utmi.c

## Purpose
- Provides Armada CP110 UTMI USB2 PHY support for up to two PHY ports.
- Handles per-port PLL, calibration, squelch, charger threshold, DP/DM swap, host/peripheral muxing, and shared PLL power control.

## Important APIs/Data Structures
- `struct mvebu_cp110_utmi` owns the UTMI register base, system-controller regmap, device pointer, and ops pointer.
- `struct mvebu_cp110_utmi_port` records port id, USB data role, DP/DM swap flag, and back pointer.
- `mvebu_cp110_utmi_port_setup()` applies per-port analog and digital tuning.
- `mvebu_cp110_utmi_phy_ops` implements `.power_on` and `.power_off`.

## Control Flow
- Probe obtains the `marvell,system-controller` syscon, maps the UTMI region, iterates child nodes, validates `reg` against two ports, reads role with `of_usb_get_dr_mode_by_phy()`, enforces only one peripheral port, applies `swap-dx-lanes`, creates PHYs, and powers each off.
- Power-on first powers the port off, configures the device controller mux for peripheral mode, enters test suspend/select mode, waits briefly, programs port setup, powers the port up through syscon, exits test select, polls impedance calibration, PLL calibration, and PLL ready, then powers the shared PLL up.
- Power-off clears the port power-up bit and shuts down the shared PLL only when no UTMI port remains powered.

## Dependencies
- Uses generic PHY, regmap/syscon, USB role helpers, OF child nodes, platform MMIO, and `readl_poll_timeout()`.
- Child nodes must carry valid `reg`; optional `swap-dx-lanes` is read from the parent.

## Integration Points
- Host or peripheral USB controllers consume the per-port PHYs through the provider.
- The single USB device controller mux is managed in `SYSCON_USB_CFG_REG`.

## Risks
- More than one peripheral role is downgraded to host with an error message.
- PLL shutdown scans all ports through syscon state, so stale power bits can keep PLL enabled.
- Calibration timeout paths fail power-on and leave partially programmed state.

## Test/Build Signals
- OF compatible `marvell,cp110-utmi-phy` and module registration are build signals.
- Runtime signals are valid child parsing, no PLL/calibration timeout messages, and USB host or peripheral link operation.
