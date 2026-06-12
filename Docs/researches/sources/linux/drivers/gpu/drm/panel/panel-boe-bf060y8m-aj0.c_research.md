# Research: sources/linux/drivers/gpu/drm/panel/panel-boe-bf060y8m-aj0.c

## Purpose
Implements a MIPI DSI DRM panel driver for the BOE BF060Y8M-AJ0 5.99-inch AMOLED panel using an SW43404 controller.

## Important APIs/data structures
- `enum boe_bf060y8m_aj0_supplies` indexes five regulators: `vcc`, `vddio`, `vci`, `elvdd`, and `elvss`.
- `struct boe_bf060y8m_aj0` stores DRM panel, DSI device, regulator bulk array, and optional reset GPIO.
- DSI on/off sequences use DCS writes, high-brightness power-save control values, sleep/display-on commands, and HS/LPM mode switching.
- Backlight ops use DCS display brightness, with non-linear raw scale.

## Control flow
- Probe allocates the DSI panel, validates/acquires regulators and some voltage/current capabilities, gets optional reset GPIO, configures four-lane RGB888 video sync-pulse DSI flags, marks `prepare_prev_first`, creates a DCS backlight, registers the panel, and attaches to the DSI host.
- Prepare enables EL supplies first, then VCC/VDDIO/VCI with required delays, resets the panel, sends the on sequence, and unwinds regulators on failure.
- Unprepare sends display-off/sleep commands in HS mode, asserts reset, and disables all regulators.
- Get-modes advertises one 1080x2160 preferred mode with physical dimensions.
- Backlight update/read writes or reads DCS brightness.

## Dependencies
Uses Linux regulator, GPIO, delay, backlight, OF, MIPI display constants, and DRM DSI/panel/modes APIs.

## Integration points
Bound by compatible `boe,bf060y8m-aj0`. Integrates with MIPI DSI hosts and the Linux backlight subsystem. Power sequencing depends on regulator names in device tree.

## Risks
Voltage support checks return `0` when unsupported and propagate that as success-like behavior from `boe_bf060y8m_aj0_init_vregs()`, which may not fail unsupported constraints as intended. The negative ELVSS supply is represented with positive microvolt limits and depends on regulator semantics. DSI off sequence toggles LPM mode flags and must restore them. Vendor command tables are opaque.

## Test/build signals
Build with `CONFIG_DRM_PANEL_BOE_BF060Y8M_AJ0`. Runtime signals include regulator acquisition/enable order, successful DSI attach, visible 1080x2160 output, DCS brightness operation, and clean regulator unwind on injected prepare failure.
