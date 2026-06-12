# Research: sources/linux/drivers/gpu/drm/bridge/chrontel-ch7033.c

## Purpose

This file implements an I2C DRM bridge for the Chrontel CH7033 video encoder. It programs paged CH7033 registers for HDMI/VGA-style output, wraps a downstream bridge, and can create a connector when the bridge chain does not request no-connector mode.

## Important APIs/Data Structures

- Register bit enums document power, input/output polarity, PLL, bypass, HDMI/LVDS select, and reset controls across CH7033 pages.
- `struct ch7033_priv` holds the regmap, downstream `next_bridge`, embedded DRM bridge, and optional connector.
- `ch7033_bridge_funcs` implements attach/detach, mode validation, enable/disable, and mode set.
- Connector helpers delegate detect and EDID/modes to the downstream bridge, falling back to no-EDID modes.
- `ch7033_regmap_config` sets 8-bit registers and values.

## Control Flow

- Probe allocates the bridge, resolves the downstream panel/bridge from port 1, initializes I2C regmap, reads model and revision IDs, sets bridge OF node, and adds the bridge.
- Attach first attaches the downstream bridge with `DRM_BRIDGE_ATTACH_NO_CONNECTOR`; if a connector is requested, it initializes a connector using the downstream bridge type/DDC and enables downstream HPD callbacks when available.
- Mode validation rejects clocks above 165 MHz and modes at or above 1920x1080 dimensions.
- Mode set resets and powers blocks, writes input and output timing registers, configures polarity, pixel clock, color swap, HDMI/VGA bypasses, PLL divisors, calibration registers, and output clock registers.
- Enable and disable switch to page 4 and toggle the reset/data path bit.
- Detach disables downstream HPD and cleans up the connector.

## Dependencies

- I2C, regmap, GPIO headers, and Linux module infrastructure.
- DRM bridge, connector, EDID, OF, atomic helpers, and probe helper APIs.
- A downstream bridge or panel discoverable from the OF graph.

## Integration Points

- Device tree compatible is `chrontel,ch7033`.
- The bridge delegates detect/EDID/HPD to `next_bridge` where those operations are advertised.
- Connector creation is supported unless the upstream attach passes `DRM_BRIDGE_ATTACH_NO_CONNECTOR`.
- I2C ID table supports `"ch7033"`.

## Risks

- The mode-set sequence contains many magic register values; incomplete datasheet knowledge is reflected in comments for unstable VGA behavior.
- Boolean and ternary precedence in polarity update expressions is easy to misread and should be handled carefully in future edits.
- The driver only accepts a narrow mode range and may reject valid displays if hardware can support them.
- Connector cleanup assumes it was initialized when detach runs; no-connector attach paths need careful lifetime handling.
- Paged register writes require correct page selection before each group.

## Test/Build Signals

- Probe should read a model ID matching CH7033 and revision low nibble 3.
- Build coverage requires `CONFIG_DRM` bridge support, I2C, regmap, and EDID helpers.
- Runtime testing should cover no-connector and connector-created attach paths, EDID fallback, HPD delegation, and several pixel-clock bands through PLL selection.
