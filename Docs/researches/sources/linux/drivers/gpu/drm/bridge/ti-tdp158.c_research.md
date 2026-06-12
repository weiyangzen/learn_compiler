# Research: sources/linux/drivers/gpu/drm/bridge/ti-tdp158.c

## Purpose
This is a compact DRM bridge driver for the TI TDP158 HDMI retimer/redriver. It powers the chip through two regulators and an optional enable GPIO, then forwards the encoder attachment to the next bridge in the display pipeline.

## Important APIs/Data Structures
- `struct tdp158` stores the embedded `drm_bridge`, downstream `next` bridge, `enable` GPIO, `vcc` and `vdd` regulators, and device pointer.
- `tdp158_bridge_funcs` provides `.attach`, `.atomic_enable`, `.atomic_disable`, and standard atomic bridge state helpers.
- `tdp158_probe()` uses `devm_drm_bridge_alloc()`, `devm_drm_of_get_bridge()`, `devm_regulator_get()`, `devm_gpiod_get_optional()`, and `devm_drm_bridge_add()`.

## Control Flow
I2C probe allocates the bridge object, resolves the downstream bridge from device-tree port 1, obtains `vcc` and `vdd`, obtains an optional low-default enable GPIO, initializes bridge metadata, and registers the bridge. Attach simply calls `drm_bridge_attach()` for the downstream bridge with the same attach flags. Atomic enable enables `vcc`, enables `vdd`, and asserts the enable GPIO. Atomic disable deasserts the enable GPIO and disables `vdd` then `vcc`.

## Dependencies
The file depends on I2C device matching for `ti,tdp158`, DRM bridge helpers, Linux regulator consumers, and GPIO descriptors. Its only display-topology dependency is the downstream bridge referenced from the device tree.

## Integration Points
It sits between an upstream DRM encoder and a downstream bridge/panel. The bridge does not create connectors, negotiate modes, or expose HPD/EDID; those responsibilities remain downstream or upstream.

## Risks
Enable continues after regulator errors, so a failed regulator enable only logs and may leave the hardware partially powered. There is no explicit ordering delay between rails and enable GPIO. Because it forwards attach flags unchanged, connector creation behavior depends on the surrounding bridge chain.

## Test/Build Signals
Builds require DRM bridge, I2C, regulator, and GPIO descriptor support. Runtime success is visible through probe completion, downstream bridge resolution, regulator acquisition, and absence of `failed to enable vcc/vdd` errors during atomic enable.
