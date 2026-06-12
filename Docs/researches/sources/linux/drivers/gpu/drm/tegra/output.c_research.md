# Research: sources/linux/drivers/gpu/drm/tegra/output.c

## Purpose
`output.c` provides common Tegra DRM output handling for connectors, panels, bridges, DDC/EDID, hotplug GPIOs, CEC notifier state, possible CRTC discovery, and suspend/resume of HPD IRQs.

## Important APIs/data structures
Public helpers include `tegra_output_connector_get_modes()`, `tegra_output_connector_detect()`, `tegra_output_connector_destroy()`, `tegra_output_probe()`, `tegra_output_remove()`, `tegra_output_init()`, `tegra_output_exit()`, `tegra_output_find_possible_crtcs()`, `tegra_output_suspend()`, and `tegra_output_resume()`. They operate on `struct tegra_output` from `drm.h`, including connector, encoder, panel, bridge, DDC adapter, EDID, HPD GPIO/IRQ, device, and CEC notifier.

## Control flow
Probe resolves panel/bridge graph endpoints, legacy `nvidia,panel`, DDC I2C adapter, fixed EDID, and optional HPD GPIO/IRQ. HPD IRQs are requested but disabled until connector initialization. Mode enumeration prefers panel modes, then fixed EDID or DDC EDID, updates the connector, updates CEC physical address, and adds modes. Detect uses HPD when present, otherwise panel presence. Init enables HPD IRQ and registers CEC for HDMI connectors; exit disables HPD IRQ.

## Dependencies
The file depends on DRM EDID, panel, bridge, OF graph, GPIO descriptor, I2C adapter, CEC notifier, and Tegra DC output matching through `tegra_dc_has_output()`.

## Integration points
HDMI and RGB use this common layer for connector resource probing and lifetime. CRTC masks are derived by matching display controllers to the output device. Connector destroy unregisters CEC and DRM connector state.

## Risks
HPD IRQ enablement is intentionally delayed to avoid races before connector registration. Device trees that mix graph endpoints with `nvidia,panel` trigger a warning. If no output-to-head mapping is found, the code falls back to mask `0x3`, which may be wrong on non-two-head systems.

## Test/build signals
Signals include panel mode discovery, DDC EDID reads, fixed EDID use, HPD events, CEC physical address updates, correct possible CRTC masks, and no leaked I2C adapters or IRQs on remove.
