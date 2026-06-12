# Research: sources/linux/drivers/phy/freescale/phy-fsl-imx8mq-usb.c

## Purpose
This driver exposes the Freescale/NXP i.MX8MQ, i.MX8MP, and i.MX95 USB PHY as a Generic PHY provider. It programs PHY control registers, enables the PHY and optional alternate clock, manages VBUS, applies board-provided signal tuning, and on i.MX95 optionally registers a Type-C orientation switch for the TCA crossbar block.

## Important APIs/Data Structures
`struct imx8mq_usb_phy` stores the Generic PHY, clocks, MMIO base, VBUS regulator, optional TCA block, and cached tuning values. `struct tca_blk` stores Type-C switch state, MMIO base, and a mutex. The driver provides `imx8mq_usb_phy_ops` and `imx8mp_usb_phy_ops`; both share power callbacks but differ in `.init`. Tuning helper functions convert device properties such as `fsl,phy-tx-vref-tune-percent`, `fsl,phy-tx-rise-tune-percent`, and PCS swing/de-emphasis properties into register field values.

## Control Flow
Probe allocates `imx8mq_usb_phy`, gets `phy` and optional `alt` clocks, maps the main PHY resource, selects the matched `phy_ops`, creates the PHY, gets the `vbus` regulator, tries to map the optional i.MX95 TCA resource, caches tuning data, and registers an OF PHY provider. `imx8mq_usb_phy_init()` performs the older reset/ref-clock/TX-enable sequence. `imx8mp_usb_phy_init()` additionally selects FSEL, disables alternate clock selection in `PHY_CTRL6`, programs SSC, applies tuning, and initializes the TCA block. Power on enables VBUS, then main and alternate clocks, and clears RX termination override; power off sets RX termination override, disables clocks, and disables VBUS. The Type-C switch callback enables the PHY clock around `tca_blk_orientation_set()`.

## Dependencies
The driver depends on Generic PHY, platform MMIO resources, Linux clock and regulator frameworks, register bit helpers, and optionally USB Type-C switch support. It uses compatible strings `fsl,imx8mq-usb-phy`, `fsl,imx8mp-usb-phy`, and `fsl,imx95-usb-phy`.

## Integration Points
USB controller drivers consume the PHY through `of_phy_simple_xlate`. Device tree supplies clocks, `vbus`, optional TCA MMIO resource, and optional PHY tuning properties. For i.MX95, Type-C orientation handling integrates with the Type-C switch class and drives TCA mux/flip state.

## Risks
`imx8mq_phy_power_on()` enables VBUS before the clock and does not disable VBUS if enabling the main clock fails, so error unwinding relies on caller behavior. Optional TCA registration returns `NULL` on switch registration failure, making orientation support silently absent rather than probe-fatal. Tuning conversion clamps many properties; incorrect board values may produce valid but suboptimal electrical settings. TCA orientation writes are protected by a mutex, but the broader PHY power state is not serialized against orientation changes beyond the callback's temporary clock enable.

## Test/Build Signals
Build coverage requires the Freescale PHY Kconfig symbol that compiles this object and Type-C switch declarations when enabled. Runtime signals are successful PHY provider registration, regulator and clock acquisition, no `dev_err_probe()` failures for `vbus`/`alt`, and working USB link bring-up after init and power-on. On i.MX95, orientation changes should update the TCA registers without clock-enable failures.
