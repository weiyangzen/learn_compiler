# Research: sources/linux/drivers/gpu/drm/bridge/lontium-lt8912b.c

## Purpose
This file implements the Lontium LT8912B DRM bridge, primarily for MIPI DSI input to HDMI/LVDS-style output paths. It configures the chip over two I2C addresses, attaches to a MIPI DSI host, forwards EDID/detect to a downstream HDMI connector bridge when present, and programs timing and LVDS/HDMI-related registers at enable time.

## Important APIs/Data Structures
- `struct lt8912` stores the DRM bridge, optional internal connector, two I2C clients/regmaps, DSI host node/device, reset GPIO, cached `videomode`, seven regulators, data lane count, and power state.
- Register helpers are organized as sequenced writers: `lt8912_write_init_config()`, `lt8912_write_mipi_basic_config()`, `lt8912_write_dds_config()`, `lt8912_write_rxlogicres_config()`, and `lt8912_write_lvds_config()`.
- `lt8912_bridge_funcs` implements attach/detach, mode validation, mode set, enable, detect, and EDID read.
- Connector helper functions are used only when the upstream attach does not request `DRM_BRIDGE_ATTACH_NO_CONNECTOR`.
- PM callbacks rerun hard power, soft power, and video setup on resume.

## Control Flow
Probe allocates state, parses device tree for reset GPIO, DSI data lanes, DSI host node, output connector node, downstream HDMI bridge, and supplies. It initializes the main and CEC/DSI I2C regmaps, registers the DRM bridge with EDID and detect ops, then creates and attaches a MIPI DSI device to the host.

Attach first attaches the downstream bridge with `DRM_BRIDGE_ATTACH_NO_CONNECTOR`. If connector creation is requested, it initializes a connector whose type comes from the downstream bridge, enables downstream HPD callback support when available, and wires it to the encoder. It then hard-powers the chip by enabling supplies and deasserting reset, and soft-powers it by writing base initialization and lane count. Mode set caches the adjusted mode; enable calls `lt8912_video_on()` to write timing, DDS, RX reset, and LVDS configuration.

## Dependencies
- Kernel subsystems: I2C/regmap, regulators, GPIO, DRM bridge/connector/EDID helpers, OF graph, and MIPI DSI.
- Device tree must supply input port 0 for DSI host and output port 1 connected to an `hdmi-connector` bridge.
- Seven supplies are expected: `vdd`, `vccmipirx`, `vccsysclk`, `vcclvdstx`, `vcchdmitx`, `vcclvdspll`, and `vcchdmipll`.
- Kconfig symbol is `CONFIG_DRM_LONTIUM_LT8912B`; Makefile target is `lontium-lt8912b.o`.

## Integration Points
- Upstream display controller sees this as a DRM bridge plus a registered MIPI DSI peripheral.
- The downstream HDMI connector bridge provides EDID, HPD, and connector type where supported.
- The driver can either expose bridge-level EDID/detect or create a legacy connector on attach.
- Runtime suspend/resume integrates with system PM through `DEFINE_SIMPLE_DEV_PM_OPS`.

## Risks
- There is substantial hardcoded register programming, including LVDS configuration comments that may not match all boards or output use cases.
- `lt8912_probe()` declares `static struct lt8912 *lt`, which is unusual for per-device probe state and could be risky if multiple devices are instantiated.
- Power sequencing is split between attach/detach and PM resume/suspend; state desynchronization can occur if attach fails after hard power.
- `ret |= regmap_write(...)` patterns can collapse exact error codes.
- The device-tree parser requires the output remote node to be compatible with `hdmi-connector`, limiting reuse with other downstream bridges.

## Test/Build Signals
- Build with `CONFIG_DRM_LONTIUM_LT8912B`, MIPI DSI, DRM panel bridge, regmap, regulator, and OF graph support.
- Probe/attach testing should cover missing DSI host deferral, missing HDMI connector, invalid lane counts, regulator failures, and dummy I2C client creation failures.
- Runtime testing should validate EDID forwarding, HPD callback path, connector polling fallback, suspend/resume reprogramming, and mode limits of 150 MHz/1920x1080.
