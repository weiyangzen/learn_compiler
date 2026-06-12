# Research: sources/linux/drivers/gpu/drm/tegra/rgb.c

## Purpose
`rgb.c` implements the Tegra display controller RGB/LVDS-style output path. It probes an RGB child output, configures pinmux-like DC output registers, manages output clocks, wraps panels/bridges, and creates the DRM encoder/connector integration.

## Important APIs/data structures
Private state is `struct tegra_rgb`, containing common `struct tegra_output`, parent `struct tegra_dc`, PLL clock handles, parent clock, and display clock. Static register tables `rgb_enable` and `rgb_disable` program DC pin output registers. Public DC-facing functions are `tegra_dc_rgb_probe()`, `tegra_dc_rgb_remove()`, `tegra_dc_rgb_init()`, and `tegra_dc_rgb_exit()`.

## Control flow
Probe finds the `rgb` child node, validates availability, allocates state, probes common output resources, gets and parents clocks, and obtains PLL references. Init creates a simple LVDS encoder, attaches helper funcs, wraps direct panels into panel bridges, attaches bridges/connectors when present, initializes common output handling, and restricts possible CRTCs to the owning DC. Encoder atomic check chooses a clocking strategy: change PLL parent rate when safe, otherwise use a divider. Encoder enable writes the enable table, sync polarities, data-enable options, data format/order, and commits DC state; disable writes the disable table and commits.

## Dependencies
The file depends on Tegra DC register helpers, DRM simple encoder/bridge connector helpers, DRM panel bridge helpers, Linux clocks, OF child nodes, and common `output.c`.

## Integration points
This output belongs only to its parent display controller, unlike HDMI and other outputs that may be routed to multiple heads. It uses `tegra_output_probe/init/remove/exit` for panel, bridge, DDC, HPD, and CEC-neutral connector handling.

## Risks
Clock parent decisions are platform-sensitive; changing shared PLL rates can disturb other peripherals, so the fallback divider path is important. Legacy device-tree handling around panels versus bridges must preserve old LVDS encoder assumptions. Pin register tables are hard-coded and not parameterized.

## Test/build signals
Signals include successful `rgb` child probing, clock parent setup, bridge/panel attachment, mode-set enable/disable with correct sync polarity, and correct possible CRTC mask limited to the owning DC.
