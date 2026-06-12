# Research: sources/linux/drivers/phy/freescale/phy-fsl-imx8-mipi-dphy.c

## Purpose

This file implements the NXP/Freescale Mixel DPHY driver for i.MX8 family SoCs. It supports MIPI D-PHY mode on i.MX8MQ-style hardware and a combo MIPI D-PHY/LVDS PHY mode on i.MX8QXP-style hardware. It exposes a generic PHY with mode, configure, validate, init, exit, power-on, and power-off operations.

## Important APIs and Data Structures

- `enum mixel_dphy_devtype` selects `MIXEL_IMX8MQ` or `MIXEL_IMX8QXP`.
- `struct mixel_dphy_devdata` describes variant-specific register offsets and whether the PHY is a combo LVDS-capable block.
- `struct mixel_dphy_cfg` stores calculated PLL parameters (`cm`, `cn`, `co`) and HS timing register values.
- `struct mixel_dphy_priv` stores regmaps, reference clock, variant data, optional LVDS syscon regmap, optional i.MX SCU IPC handle, slave status, and alias id.
- `mixel_dphy_phy_ops` implements generic PHY callbacks for init, exit, power, mode, configure, and validate.
- `get_best_ratio()` approximates HS clock/reference clock ratios using continued fractions.

## Control Flow

Probe maps the DPHY MMIO resource, creates an MMIO regmap, gets the `phy_ref` clock, and loads variant match data. Combo variants also resolve an LVDS syscon phandle, obtain the `mipi-dphy` alias id, and get an SCU IPC handle. The driver then creates a generic PHY and registers a simple OF PHY provider.

`mixel_dphy_set_mode()` enforces variant constraints: combo PHYs only accept LVDS mode, while non-combo PHYs only accept MIPI D-PHY mode. Combo mode changes are forwarded to SCU firmware through `imx_sc_misc_set_control(..., IMX_SC_C_MODE, ...)`.

For MIPI D-PHY configuration, `mixel_dphy_config_from_opts()` validates the HS clock rate, derives CM/CN/CO PLL settings from the reference clock, calculates LP-clock-based prepare timing, derives zero/trail timings from NXP BSP formulas, and chooses RX HS settle values. `mixel_dphy_configure_mipi_dphy()` then writes calibration, auto-power-down, RX, test, timing, and PLL registers.

For LVDS configuration, `mixel_dphy_configure_lvds_phy()` records slave status, configures LVDS electrical control in the syscon, sets SCU dual-mode control, derives a CO divider so VCO remains within 640 MHz to 1.5 GHz, writes `DPHY_CO`, and sets the reference clock rate to the LVDS differential clock rate.

Power-on enables `phy_ref`, then dispatches by current PHY mode. MIPI power-on enables PLL, waits for `DPHY_LOCK`, then powers the DPHY. LVDS power-on enables LVDS output, powers DPHY and PLL, and skips lock polling for slave LVDS PHYs. Power-off powers both blocks down, disables LVDS output when in LVDS mode, and disables the reference clock.

## Dependencies

The driver depends on generic PHY, generic MIPI D-PHY configure options, LVDS PHY options, regmap MMIO, clock APIs, OF/platform probing, syscon, and i.MX SCU firmware IPC for combo mode. It includes `dt-bindings/firmware/imx/rsrc.h` for MIPI resource IDs.

The OF compatibles are `fsl,imx8mq-mipi-dphy` and `fsl,imx8qxp-mipi-dphy`.

## Integration Points

MIPI DSI or CSI/bridge consumers use generic PHY mode/configuration APIs to set MIPI timing and power state. LVDS display consumers use `PHY_MODE_LVDS` with LVDS configure options, including lanes, bits per lane per clock cycle, differential clock rate, and slave status.

Combo PHY integration also depends on a `fsl,syscon` phandle, valid `mipi-dphy` aliases, and SCU firmware controls `IMX_SC_C_MODE` and `IMX_SC_C_DUAL_MODE`.

## Risks

Mode handling is strict. A combo PHY rejects MIPI D-PHY mode in this driver, and a non-combo PHY rejects LVDS mode. Consumers must call `set_mode()` before configure/power operations so `phy->attrs.mode` is valid.

PLL and timing calculations depend on valid reference clock rates and MIPI timing inputs. Bad or borderline inputs return `-EINVAL` or `-ERANGE`, but there is no broad hardware fallback beyond those checks.

For LVDS, slave PHYs intentionally skip lock polling. This avoids false failures for slave operation but reduces direct readiness confirmation.

## Test and Build Signals

Build signal: `CONFIG_PHY_MIXEL_MIPI_DPHY=y/m` compiles this file and requires generic PHY MIPI DPHY and regmap MMIO support.

Runtime signals include successful regmap creation, `phy_ref` clock acquisition, optional syscon and SCU IPC acquisition for combo variants, successful validation of MIPI or LVDS options, and absence of `Could not get DPHY lock` or `Could not get LVDS PHY lock` errors. Hardware tests should cover MIPI DSI link bring-up across representative HS clock rates and LVDS single/dual-mode operation on combo SoCs.
