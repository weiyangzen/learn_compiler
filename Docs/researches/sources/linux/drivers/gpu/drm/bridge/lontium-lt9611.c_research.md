# Research: sources/linux/drivers/gpu/drm/bridge/lontium-lt9611.c

## Purpose
This file implements the Lontium LT9611 MIPI DSI to HDMI bridge. It supports one or two DSI inputs, HDMI HPD/detect/EDID, mode validation, HDMI infoframe programming through bridge HDMI ops, HDMI audio, and extensive register programming for MIPI RX, PLL/PCR, HDMI TX digital and PHY blocks.

## Important APIs/Data Structures
- `struct lt9611` stores the DRM bridge, downstream bridge, regmap, DSI graph nodes/devices, AC/DC HDMI PHY mode, reset/enable GPIOs, regulator bulk data, I2C client, connector status, and a 256-byte EDID buffer.
- `lt9611_bridge_funcs` exposes detect, EDID, HPD, atomic pre-enable/enable/disable/post-disable, input bus format negotiation, HDMI infoframe ops, TMDS rate validation, and HDMI audio callbacks.
- HDMI infoframes are written with per-type register offsets and enable bits in `0x843d`.
- EDID is read through the chip DDC engine in 32-byte chunks into `edid_buf`.
- Audio uses DRM bridge HDMI audio hooks rather than a separate platform HDMI codec device.

## Control Flow
Probe initializes I2C/regmap, parses DSI input nodes and downstream output bridge on port 2, acquires GPIOs and supplies, asserts HDMI 5V if present, enables regulators, resets the chip, reads revision, requests threaded IRQ, disables default audio infoframe, registers an HDMI-A bridge with HDMI/audio ops, attaches primary and optional secondary DSI devices, and enables HPD interrupts.

Atomic enable retrieves the adjusted mode from atomic connector/CRTC state, programs MIPI digital input, TX PLL, MIPI video timing, PCR, powers the chip into work mode, programs MIPI analog input, updates HDMI infoframes, configures HDMI/DVI digital mode and PHY, delays for link stability, logs video check values, and enables HDMI output. Atomic disable disables HDMI output and powers off the TX block. Pre-enable wakes the chip from sleep if needed; post-disable puts it into sleep mode.

## Dependencies
- Kernel subsystems: I2C/regmap, MIPI DSI, IRQ, GPIO, regulators, DRM bridge/atomic/EDID helpers, DRM HDMI state helpers, and OF graph.
- Device tree uses ports 0/1 for primary/secondary DSI and port 2 for output bridge.
- Kconfig symbol is `CONFIG_DRM_LONTIUM_LT9611`; Makefile target is `lontium-lt9611.o`.

## Integration Points
- Upstream DSI hosts are attached as `mipi_dsi_device`s with 4 lanes, RGB888, video sync pulse mode, and HSE.
- Downstream bridge is attached directly and provides the HDMI connector path.
- HPD IRQs call `drm_kms_helper_hotplug_event()`; bridge HPD enable unmasks chip HPD interrupts.
- HDMI infoframe/audio integration is through DRM bridge HDMI ops and connector HDMI helpers.

## Risks
- Many register writes do not check return codes, especially inside timing and infoframe paths.
- EDID support is limited to base plus one extension block; further blocks return `-EINVAL`.
- High resolutions above 2000 pixels wide require both DSI ports; mode validation returns `MODE_PANEL` if only one DSI is present.
- Atomic enable contains long delays, including 500 ms before video check.
- The driver assumes 4 DSI lanes for each attached DSI device and does not parse per-link lane counts.

## Test/Build Signals
- Build with `CONFIG_DRM_LONTIUM_LT9611`, DRM HDMI helpers, MIPI DSI, regmap, regulator, GPIO, IRQ, and OF graph support.
- Probe validation should cover one-DSI and dual-DSI topologies, missing IRQ, missing output bridge, regulator failures, and revision read failure.
- Runtime validation should include HPD connect/disconnect IRQs, EDID reads, HDMI vs DVI sink behavior, infoframe writes/clears, 4K30 TMDS-rate limit, 48 kHz and 96 kHz audio, and sleep/wake sequencing.
