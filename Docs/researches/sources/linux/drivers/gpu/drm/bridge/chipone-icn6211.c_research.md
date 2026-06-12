# Research: sources/linux/drivers/gpu/drm/bridge/chipone-icn6211.c

## Purpose

This file implements the Chipone ICN6211 MIPI DSI-to-RGB/DPI bridge. It can operate either as a DSI peripheral programmed over DSI generic packets or as an I2C-controlled bridge that creates and attaches its own MIPI DSI device.

## Important APIs/Data Structures

- `struct chipone` stores device resources, regmap, bridge state, cached mode, downstream panel bridge, optional DSI device, enable GPIO, regulators, reference clock, and transport mode.
- `chipone_regmap_config` plus DSI regmap bus callbacks abstract register access over I2C or MIPI DSI.
- `chipone_bridge_funcs` provides atomic pre-enable, enable, post-disable, mode set, attach, and input bus format callbacks.
- `chipone_configure_pll()` searches divider/multiplier settings for the requested pixel clock using either external `refclk` or DSI HS clock.
- The driver registers both a `mipi_dsi_driver` and an `i2c_driver`.

## Control Flow

- Common probe allocates the bridge, parses regulators, enable GPIO, optional `refclk`, and the downstream panel bridge.
- DSI probe initializes regmap over MIPI DSI, stores the DSI device, adds the bridge, and attaches the DSI link.
- I2C probe initializes I2C regmap, adds the bridge, locates the upstream DSI host from the OF graph, creates a DSI device, and attaches it.
- Pre-enable turns on optional regulators and reference clock, asserts the enable GPIO, and waits for the chip to power up.
- Mode set caches the adjusted mode; atomic enable validates chip IDs, selects programming transport, writes timing, DSI lane, polarity, PLL, and final configuration registers.
- Post-disable turns off the reference clock, regulators, and enable GPIO.
- Module init registers the DSI driver when MIPI DSI is enabled and always registers the I2C driver; exit unregisters both in reverse order.

## Dependencies

- DRM bridge, atomic helper, OF graph, panel/bridge lookup, and media bus formats.
- MIPI DSI framework for DSI-device mode and host-created mode.
- I2C and regmap for register access.
- Regulators, GPIO consumer API, optional clocks, and sleep delays.

## Integration Points

- Device tree compatible is `chipone,icn6211`.
- Port 0 connects to a DSI host; port 1 connects to the RGB/DPI panel bridge.
- The bridge reports `DRM_MODE_CONNECTOR_DPI` and requests `MEDIA_BUS_FMT_RGB888_1X24` input.
- DSI attachment sets RGB888, video burst, low-power mode, no EOT, lane count from `data-lanes` or default four lanes, fixed HS/LP rates.

## Risks

- The driver supports two control transports; register access must match whether the chip is in I2C or DSI configuration mode.
- PLL search can fail silently into poor values if no exact divider combination exists, so clock tolerance depends on the chosen best delta.
- Atomic enable aborts configuration on unexpected chip IDs but does not return an error from the void callback.
- Optional regulator failures are logged in pre-enable but do not abort later register programming.
- I2C probe-created DSI devices must be unregistered correctly on attach failure to avoid leaked devices.

## Test/Build Signals

- Build coverage should include I2C and, when enabled, `CONFIG_DRM_MIPI_DSI`.
- Probe should find the downstream panel bridge and, for I2C mode, defer until the upstream DSI host exists.
- Runtime enable should read vendor/device IDs `0xc1:0x62:0x11` before writing the timing sequence.
- Bus-format negotiation should request RGB888 input, and panel display should validate polarity and PLL configuration.
