# Research: sources/linux/drivers/gpu/drm/bridge/ti-tfp410.c

## Purpose
This driver supports the TI TFP410 DVI transmitter as a DRM bridge. It can bind either as a platform device or, when I2C support is enabled, as an I2C device, though the file notes that I2C configuration is not implemented and the I2C path still uses default timings.

## Important APIs/Data Structures
- `struct tfp410` embeds a `drm_bridge`, optional `drm_connector`, bus format, hotplug delayed work, optional `powerdown` GPIO, bridge timings, and device pointer.
- `tfp410_bridge_funcs` handles attach/detach, enable/disable, mode validation, atomic bridge state, input bus format negotiation, and atomic bus flag setup.
- `tfp410_con_funcs` and `tfp410_con_helper_funcs` implement connector detection and mode enumeration when the bridge is allowed to create a connector.
- `tfp410_parse_timings()` derives bus flags, bus width, and deskew timing from DT endpoint properties for non-I2C mode.

## Control Flow
Module init attempts to register the optional I2C driver and the platform driver, tracking which registrations succeeded. Probe calls `tfp410_init()`, which validates device-tree data, allocates the bridge, sets DVI-D type and timing pointer, parses timings, resolves the next bridge on port 1, obtains the optional powerdown GPIO defaulting high, and registers the bridge. Attach first attaches the downstream bridge without allowing it to create a connector; if this bridge should create one, it configures polling or downstream HPD callback, initializes a DDC-aware connector, assigns bus formats, and attaches the encoder. Enable clears powerdown; disable asserts it. Detach disables downstream HPD and cancels debounce work.

## Dependencies
The driver depends on DRM bridge, connector, EDID, probe helper, atomic helper, media bus format definitions, GPIO descriptors, DT graph helpers, platform bus, workqueues, and optional I2C. The downstream bridge must provide connector type, DDC, EDID, detect, or HPD capabilities as appropriate.

## Integration Points
It integrates an RGB input bus to a DVI output bridge chain, passing mode detection/EDID to the downstream bridge when available and creating a connector itself when the upstream caller does not request `DRM_BRIDGE_ATTACH_NO_CONNECTOR`. Endpoint `pclk-sample`, `bus-width`, and `ti,deskew` properties shape the input bus contract exposed to upstream components.

## Risks
The I2C path cannot program hardware registers, so defaults must match board strapping. Unsupported `pclk-sample`, `bus-width`, or `ti,deskew` values fail probe. HPD debounce is delayed by 1100 ms, so hotplug responsiveness is intentionally slow. If downstream bridge capabilities are missing, the connector falls back to polling and no-EDID modes.

## Test/Build Signals
Build signals include successful platform registration and optional I2C registration. Runtime validation should cover 25-165 MHz mode rejection, EDID fallback to 1024x768 preferred no-EDID modes, connector hotplug behavior through downstream HPD or polling, and correct powerdown GPIO transitions.
