# Research: sources/linux/drivers/reset/reset-imx8mp-audiomix.c

## Purpose
This file implements auxiliary-bus reset control for NXP i.MX8MP AudioMix and i.MX8ULP LPAV reset lines.

## Important APIs/data structures
`struct imx8mp_reset_map` maps reset IDs to register offsets and bits. `struct imx8mp_reset_info` holds the map and number of lines. `struct imx8mp_audiomix_reset` stores regmap, reset info, and `reset_controller_dev`.

## Control flow
Auxiliary probe selects reset info from the auxiliary ID, initializes reset-controller fields, obtains a regmap either from the parent or by mapping the parent's resource, and registers the controller. Assert/deassert call `imx8mp_audiomix_update()` to write the mapped bit with per-line polarity.

## Dependencies
The driver depends on auxiliary bus, regmap, MMIO resource mapping, device resources, and reset-controller APIs.

## Integration points
Auxiliary IDs include `clk_imx8mp_audiomix.reset` and `clk_imx8ulp_audiomix.reset`. The parent clock/audio block is expected to instantiate the auxiliary device and often provide a regmap.

## Risks
The fallback regmap path maps the parent resource and registers an iounmap cleanup only when it cannot use the parent regmap. Reset maps are sparse hardware contracts and must match binding reset IDs.

## Test/build signals
Built by `CONFIG_RESET_IMX8MP_AUDIOMIX`, which selects `AUXILIARY_BUS`. Probe success requires valid auxiliary ID data and a parent regmap or mappable parent resource.
