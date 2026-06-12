# Research: sources/linux/drivers/gpu/drm/bridge/ti-dlpc3433.c

## Purpose

`ti-dlpc3433.c` is an I2C DRM bridge driver for the TI DLPC3433 MIPI DSI display controller used in DLP projection systems. It receives video over MIPI DSI, configures the controller over I2C/regmap, forwards to a downstream bridge, and programs image sizing, source selection, DSI input enable, and RGB LED enable during atomic enable.

## Important APIs and Data Structures

- `enum cmd_registers` lists DLPC command register addresses for input source, image crop, display size, image freeze, DSI clock/port, LED controls, and device ID.
- `struct dlpc` stores device, DRM bridge, next bridge, upstream DSI host node/device, cached display mode, enable GPIO, regulators, regmap, and DSI lane count.
- `dlpc_regmap_config` describes 8-bit registers/values, Maple cache, volatile command range, and non-incrementing write commands for multi-byte image and clock commands.
- `dlpc_bridge_funcs` provides atomic state helpers, input bus format negotiation, pre-enable, enable, post-disable, mode_set, and attach.
- `dlpc_host_attach()` creates and attaches a generated MIPI DSI device for the upstream host.

## Control Flow

Probe allocates the bridge, initializes I2C regmap, parses device tree resources, stores driver data, adds the DRM bridge, and attaches to the upstream MIPI DSI host. DT parsing obtains the `enable` GPIO, `vcc_intf` and `vcc_flsh` regulators, downstream bridge on port 1, DSI lane count from port 0, and the remote host node.

Pre-enable asserts the enable GPIO, waits 500 ms, enables both regulators, and waits again. Mode set stores the adjusted mode. Atomic enable reads and validates the device ID, freezes image updates while programming, enables the DSI port, writes image crop/display/input sizes using non-incrementing writes, selects external video input, selects DSI as external source format, unfreezes the image, and enables RGB LEDs. Post-disable disables regulators, waits, deasserts enable GPIO, and waits for shutdown.

## Dependencies

The driver depends on DRM bridge atomic helpers, DRM OF bridge lookup, DRM MIPI DSI helpers, regmap, I2C, GPIO, regulators, media bus format definitions, OF graph, and delays. It requires a downstream bridge at output port 1 and an upstream DSI host connected to input port 0.

## Integration Points

The bridge attaches downstream through `drm_bridge_attach()` to `next_bridge`, and upstream by registering a MIPI DSI device named `dlpc3433`. The DSI device is configured for video burst mode, RGB565 format, and the lane count found in the device tree. The bridge advertises RGB888 input bus format to the upstream atomic bus-format negotiation despite configuring the DSI peripheral as RGB565.

## Risks

Power sequencing uses long fixed sleeps and logs regulator enable failures without aborting the pre-enable sequence. `dlpc_host_attach()` uses non-devm `mipi_dsi_device_register_full()` but then `devm_mipi_dsi_attach()`, so lifetime and detach behavior need scrutiny if probe fails after registration. The driver validates only a single device ID nibble during enable and has no mode_valid callback, so invalid projector timings may be accepted until hardware programming. The apparent RGB888 bus-format advertisement and RGB565 DSI format configuration are an integration mismatch to verify.

## Test and Build Signals

Build coverage should include I2C, regmap, DRM bridge, DRM MIPI DSI, DRM OF, GPIO, regulator, and media bus format support. Runtime signals include successful DT parsing, DSI host attach, device ID `0x01`, correct non-incrementing writes for image sizing, visible transition out of image freeze, DSI input display, LED enable, and clean regulator/GPIO sequencing across enable/disable.
