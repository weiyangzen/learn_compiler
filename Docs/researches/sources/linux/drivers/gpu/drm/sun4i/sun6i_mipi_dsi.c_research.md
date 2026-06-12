# Research: sources/linux/drivers/gpu/drm/sun4i/sun6i_mipi_dsi.c

## Purpose
This file implements the Allwinner MIPI DSI host and DRM encoder/connector for A31/A64/A100-class display pipelines. It builds DSI packets, programs video timing, drives the D-PHY, and supports a limited set of DCS transfers.

## Important APIs/Data Structures
- `struct sun6i_dsi` is the shared host/encoder/connector state declared in the header.
- Packet helpers compute ECC/CRC and build sync, blanking, pixel, and DCS packet headers.
- Instruction helpers program the hardware micro-instruction sequencer for LP transmit/receive and HS clock/data modes.
- `sun6i_dsi_encoder_enable()` performs regulator/reset/clock, register, D-PHY, panel, and HS start sequencing.
- MIPI host ops implement `.attach`, `.detach`, and `.transfer`.
- Component hooks bind the DRM encoder and connector.

## Control Flow
Probe maps registers, gets supply/reset/clocks/D-PHY, attaches the bus clock to regmap, registers a MIPI DSI host, then registers the component. Device attach stores the panel/device and triggers hotplug after DRM registration. Bind creates a DSI encoder and connector. Encoder enable powers resources, initializes instruction state, programs video start delay, burst/DRQ, format, timing packets, configures/powers the D-PHY, prepares/enables the panel, then starts HS clock and data. Transfers wait for sequencer completion and dispatch short write, long write, or one-byte DCS read.

## Dependencies
The file depends on Linux clk, reset, regulator, regmap, PHY/MIPI-DPHY, CRC, component, and DRM MIPI DSI, panel, connector, and simple encoder helpers.

## Integration Points
It is selected by TCON channel 0 as `DRM_MODE_ENCODER_DSI`; `sun4i_tcon0_mode_set_cpu()` reads DSI format and lane count through `encoder_to_sun6i_dsi()`. Panels attach through the MIPI DSI host API.

## Risks
Several timing values are BSP-derived or marked uncertain. The transfer path supports only selected DCS/generic messages and one-byte DCS reads. Panel enable occurs before HS mode due to command-transfer limitations. Clock handling differs by variant, including exclusive 297 MHz mod clock on A31.

## Test/Build Signals
Build signal is successful compilation with MIPI DSI and PHY APIs. Runtime signals include host registration, panel attach hotplug, successful panel DCS init commands, D-PHY power-on, visible DSI video, and clean disable with regulator/reset/clock teardown.
