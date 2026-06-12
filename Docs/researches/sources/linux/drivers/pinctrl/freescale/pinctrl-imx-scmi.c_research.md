# Research: sources/linux/drivers/pinctrl/freescale/pinctrl-imx-scmi.c

## Purpose

This file implements an i.MX pinctrl driver that programs pins through the SCMI pinctrl protocol instead of direct IOMUXC MMIO. It targets allowlisted i.MX94, i.MX95, and i.MX952 machines.

## Important APIs/Data Structures

`struct scmi_pinctrl_imx` stores the device, SCMI protocol handle, registered pinctrl device, pinctrl descriptor, and SCMI pinctrl ops. Vendor-specific config IDs encode mux, pad config, daisy ID/config, and extension values. The main callbacks are `pinctrl_scmi_imx_dt_node_to_map()`, pinconf get/set/debug functions, a no-op mux setter, `scmi_pinctrl_imx_get_pins()`, and `scmi_pinctrl_imx_probe()`.

## Control Flow

Probe checks for an SCMI handle and an allowlisted machine, gets the SCMI pinctrl protocol, allocates state, fetches pin names from firmware, registers the pinctrl device, and enables it. DT map parsing reads `fsl,pins` entries, converts each pin's mux/config/daisy fields into packed pinconf entries, and emits `PIN_MAP_TYPE_CONFIGS_PIN` maps. Mux setting is intentionally postponed because mux and config are sent together via `settings_conf()`.

## Dependencies

The file depends on SCMI protocol APIs, generic pinctrl/pinmux/pinconf helpers, OF machine compatibility checks, and `fsl,pins`-style i.MX bindings. It includes private pinctrl headers for generic lookup helpers.

## Integration Points

It registers as an SCMI driver for `SCMI_PROTOCOL_PINCTRL` named `pinctrl-imx`. Device tree provides `fsl,pins` groups, while firmware provides the pin inventory and performs the actual hardware programming.

## Risks

`pinctrl_scmi_imx_dt_free_map()` frees only the map array, while per-pin `configs` arrays allocated by `kmemdup_array()` are not visibly freed in this subset. `pinctrl_scmi_imx_pinconf_dbg_show()` calls the get helper twice. The static `daisy_off` is selected once by machine compatible and shared across invocations. Unsupported machines fail probe even if SCMI is present.

## Test/Build Signals

Build signals require `CONFIG_PINCTRL_IMX_SCMI`, SCMI protocol headers, generic pinconf, generic groups, and generic functions. Runtime signals include SCMI protocol discovery, pin count/name retrieval from firmware, successful parsing of `fsl,pins`, and successful `settings_conf()` calls for mux/config/daisy combinations.
