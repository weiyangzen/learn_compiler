# Research: sources/linux/drivers/reset/reset-imx7.c

## Purpose
This file implements the NXP i.MX7/i.MX8M SRC reset controller for i.MX7D, i.MX8MQ, and i.MX8MP variants.

## Important APIs/data structures
`struct imx7_src_signal` maps reset IDs to register offsets and bits. `struct imx7_src_variant` holds variant-specific signal tables and ops. `struct imx7_src` stores a regmap, variant pointer, and reset-controller device.

## Control flow
Probe selects variant data from OF, obtains a syscon regmap from the SRC node, attaches a regmap config, and registers the reset controller. i.MX7 uses simple bit updates. i.MX8MQ and i.MX8MP variants implement different set paths, including special handling for PCIEPHY and other reset sequences, then expose assert/deassert callbacks.

## Dependencies
The driver depends on platform bus, OF match data, `MFD_SYSCON`, regmap, and reset-controller APIs.

## Integration points
OF compatibles are `fsl,imx7d-src`, `fsl,imx8mq-src`, and `fsl,imx8mp-src`. Kconfig `RESET_IMX7` selects `MFD_SYSCON`.

## Risks
Variant signal tables are hardware-specific. Some reset IDs require special sequences rather than simple bit toggles; using the wrong compatible would produce incorrect behavior.

## Test/build signals
Built by `CONFIG_RESET_IMX7`. Runtime success requires the SRC syscon regmap and correct variant matching.
