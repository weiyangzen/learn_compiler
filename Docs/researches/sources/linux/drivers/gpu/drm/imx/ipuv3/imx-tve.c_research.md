# Research: sources/linux/drivers/gpu/drm/imx/ipuv3/imx-tve.c

## Purpose
`imx-tve.c` implements the i.MX53 TVEv2 encoder integration for IPUv3 DRM, currently limited to VGA mode. It configures TVE registers, DAC regulator, DDC/EDID, a derived TVE DI clock, connector/encoder objects, and cable-detection interrupt handling.

## Important APIs/Data Structures
`struct imx_tve` stores mode, DI sync pins, regmap, DAC regulator, DDC adapter, TVE clock, DI selector clock, registered `tve_di` clock, and derived DI clock. `struct imx_tve_encoder` embeds both connector and encoder. Key functions are `tve_enable()`, `tve_disable()`, `tve_setup_vga()`, connector get_modes/mode_valid callbacks, encoder mode_set/enable/disable/atomic_check callbacks, TVE clock ops, `tve_clk_init()`, `of_get_tve_mode()`, `imx_tve_bind()`, and `imx_tve_probe()`.

## Control Flow
Probe optionally finds a DDC I2C adapter, requires `fsl,tve-mode = "vga"`, reads sync pins, maps registers through MMIO regmap, requests IRQ, enables the optional DAC regulator, obtains `tve` and `di_sel` clocks, registers a `tve_di` divider clock, verifies the TVEv2 default register value, disables cable detection, and registers as a component. Bind allocates an encoder and connector, parses possible CRTCs, initializes connector helpers, and attaches encoder to connector. Mode set programs the TVE clock at roughly 2x pixel rate, sets DI clock and parent, enables IPU clock input, and runs VGA setup. Encoder enable/disable gates the TVE block.

## Dependencies
The file depends on common clock provider APIs, regmap MMIO, regulator framework, I2C DDC, DRM connector/encoder helpers, and IPUv3 DRM shared `imx_crtc_state`. It uses `imx_drm_encoder_parse_of()` from the core driver.

## Integration Points
TVE atomic check writes `MEDIA_BUS_FMT_GBR888_1X24` and DI pin numbers into `imx_crtc_state` for IPU DI programming. The TVE DI clock can become parent of the IPU DI selector during mode set. EDID modes come from DDC when present.

## Risks
TVOUT mode is explicitly unsupported, and probe rejects anything other than VGA. `imx_tve_connector_mode_valid()` requires exact rounded clock matches, which may reject otherwise plausible modes. The threaded IRQ currently only clears status and does not report connector status changes. A global static `tve_regmap_config.lock_arg` is assigned per probe, which is acceptable for typical single-device use but should be considered if multiple instances were ever possible.

## Test/Build Signals
Build requires `CONFIG_DRM_IMX_TVE`, `COMMON_CLK`, and `REGMAP_MMIO`. Runtime signals include successful default register verification, DAC voltage warning only when regulator voltage differs from 2.75 V, EDID modes via DDC, accepted VGA modes with exact clock rounding, and correct RGB analog output after `tve_setup_vga()`.
