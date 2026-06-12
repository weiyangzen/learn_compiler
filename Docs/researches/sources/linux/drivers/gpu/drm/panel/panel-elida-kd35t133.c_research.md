# Research: sources/linux/drivers/gpu/drm/panel/panel-elida-kd35t133.c

## Purpose

This file implements a DRM MIPI-DSI driver for the Elida KD35T133 3.5-inch panel. It manages reset and two supply rails, sends a vendor-provided DSI initialization sequence, advertises a fixed 320x480 display mode, and reports panel orientation from device tree.

## Important APIs/Data Structures

- `struct kd35t133` stores the device pointer, embedded `drm_panel`, optional reset GPIO, `vdd` and `iovcc` regulators, and `enum drm_panel_orientation`.
- `KD35T133_CMD_*` macros name vendor command registers for gamma, power, VCOM, frame-rate, inversion, interface, image, and adjustment controls.
- `kd35t133_init_sequence()` sends the vendor initialization commands through `mipi_dsi_multi_context`.
- `default_mode` is the fixed 320x480 mode with 17 MHz clock and 42 mm by 82 mm physical size.
- `kd35t133_funcs` provides prepare, unprepare, get-modes, and get-orientation callbacks.

## Control Flow

- Probe allocates driver state, gets optional reset GPIO and required `vdd`/`iovcc` regulators, reads panel orientation, configures one-lane RGB888 DSI video burst with low-power/no-EOT/non-continuous clock flags, binds the backlight, adds the panel, and attaches DSI.
- `kd35t133_prepare()` enables `vdd`, then `iovcc`; waits; pulses reset high then low; exits sleep mode; waits 250 ms; sends the vendor initialization sequence; turns display on; then waits 50 ms.
- Error handling in prepare disables the already-enabled regulators on failures after regulator enablement.
- `kd35t133_unprepare()` sends display-off and sleep-in, checks the accumulated DSI error before power-off, asserts reset high, then disables `iovcc` and `vdd`.
- `kd35t133_get_modes()` duplicates `default_mode`, marks it preferred, sets connector physical size, and adds it to the connector.
- Remove detaches from the DSI host and removes the DRM panel.

## Dependencies

- DRM panel, DRM mode, and DRM MIPI-DSI helpers provide the panel callback model, mode advertisement, DSI attach, and DCS command helpers.
- Linux regulator and GPIO descriptor APIs implement power/reset control.
- `of_drm_get_panel_orientation()` supplies orientation metadata from device tree.
- Device tree supplies `elida,kd35t133`, `vdd`, `iovcc`, optional `reset-gpios`, optional backlight, and orientation.

## Integration Points

- The panel is a one-lane MIPI-DSI RGB888 video panel using low-power command mode for configuration.
- Orientation is exposed both through `.get_orientation` and through connector setup by DRM users that consume panel orientation.
- Backlight integration is delegated to the standard DRM panel backlight lookup.
- The fixed mode and physical dimensions allow DRM connectors to expose a complete preferred mode without EDID.

## Risks

- The init sequence is explicitly vendor-supplied with minimal documentation, so changes require hardware validation.
- `unprepare()` returns immediately on DSI command failure and skips reset assertion/regulator disable in that case, which may leave the panel powered if the sleep/display-off command fails.
- Reset GPIO is optional but the sequence depends on the panel being in a known state; boards without reset need reliable power-on defaults.
- DSI mode flags and one-lane configuration are fixed; variants with different lanes or burst requirements need separate support.

## Test/Build Signals

- Build signal: the module should compile with DRM MIPI-DSI panel support and export an OF match for `elida,kd35t133`.
- Probe signal: regulator acquisition, orientation parsing, backlight lookup, panel add, and DSI attach should complete.
- Runtime signal: one preferred 320x480 mode should appear, orientation should match DT, and prepare should complete without accumulated DSI errors.
- Failure signals include regulator deferral, `mipi_dsi_attach failed`, DSI command errors during sleep/init, or incorrect reset polarity.
