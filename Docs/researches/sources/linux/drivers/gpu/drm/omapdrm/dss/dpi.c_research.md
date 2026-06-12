# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/dpi.c

## Purpose
This file implements the DPI output bridge for omapdrm DSS. It creates a DRM bridge and OMAP DSS output for a device-tree DPI port, chooses a DISPC manager/channel, validates and adjusts display modes through DSS/DISPC clock calculations, manages optional PLL and regulator resources, and enables or disables the LCD manager for DPI scanout.

## Important APIs/Data Structures
- `struct dpi_data` stores the platform device, DSS model, parent `struct dss_device`, DPI port ID, optional VDDS_DSI regulator, selected clock source, optional DSS PLL, LCD manager configuration, current pixel clock, data-line width, `struct omap_dss_device` output, and embedded `struct drm_bridge`.
- `dpi_init_port()` allocates and initializes per-port DPI state from a DSS device-tree port and endpoint.
- `dpi_uninit_port()` unregisters and cleans up a previously initialized DPI port.
- DRM bridge callbacks are provided by `dpi_bridge_funcs`: `attach`, `mode_valid`, `mode_fixup`, `mode_set`, `enable`, and `disable`.
- Clock helper state is carried in `struct dpi_clk_calc_ctx`, which stores requested pixel-clock bounds and selected PLL/DSS/DISPC divider results.

## Control Flow
Port initialization allocates `struct dpi_data` with `devm_drm_bridge_alloc()`, finds the first endpoint, reads its `data-lines` property, records platform/DSS/model state, initializes the SoC-specific VDDS_DSI regulator when needed, creates a DRM DPI bridge, derives the output name and ID from the port `reg` value, chooses a hardcoded DISPC channel for the DSS model and port ID, initializes the OMAP DSS output against the next bridge, and registers it.

Bridge attach requires `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, lazily initializes a usable PLL for the selected clock source, and attaches the next bridge. Mode validation rejects widths not divisible by eight and zero clocks, then calls `dpi_clock_update()` to determine whether a realizable pixel clock exists. Mode fixup recalculates and writes the adjusted clock back into the DRM mode. Mode set stores the adjusted pixel clock in Hz for enable.

Enable first enables the optional regulator, gets DISPC runtime PM, routes the DPI source to the selected DISPC channel, enables the PLL if present, programs either PLL-derived or DSS-fck-derived clocking, configures the LCD manager for bypass pad mode, non-stall operation, requested data-line width, and LCD enable polarity, delays briefly, and enables the DSS manager. Error paths unwind PLL, DISPC runtime, and regulator state in reverse order. Disable turns off the manager, returns the LCD clock source to FCK when a PLL was used, disables the PLL, releases DISPC runtime PM, and disables the regulator.

## Dependencies
The implementation depends on Linux clock, delay, platform, regulator, device-tree graph, and SoC matching APIs. It depends on DRM bridge APIs and OMAP DSS helpers for PLL discovery/configuration, DSS clock calculation, DISPC divider calculation, LCD clock source selection, DPI source routing, manager configuration, and manager enable/disable. `dispc_div_calc()` and `dispc_runtime_get()/put()` are the key DISPC dependencies from `dispc.c`.

## Integration Points
DPI is initialized by the parent DSS code for each DPI output port. Its `struct omap_dss_device` registers as an OMAP DPI output and connects the internal DRM bridge to `output.next_bridge`. It feeds `struct dss_lcd_mgr_config` into `dss_mgr_set_lcd_config()`, which eventually programs DISPC manager registers. It also coordinates with DSS PLL providers through clock-source IDs such as `DSS_CLK_SRC_PLL1_1`, `DSS_CLK_SRC_PLL1_3`, `DSS_CLK_SRC_PLL2_1`, `DSS_CLK_SRC_PLL2_3`, and `DSS_CLK_SRC_FCK`.

## Risks
Channel selection is hardcoded by DSS model and port ID, so new hardware variants or unusual device-tree layouts may route DPI to the wrong manager unless the mapping is updated. Mode validation requires `hdisplay` to be divisible by eight and relies on clock search ranges; valid panels can be rejected if clock tolerance or divider constraints are too strict. High pixel clocks skip odd divisors to avoid duty-cycle problems, which further narrows available modes. PLL initialization is lazy and silently falls back to FCK when no usable PLL exists. Enable sequencing spans regulator, runtime PM, source routing, PLL, clocks, manager setup, and bridge chain state; failures must continue to unwind in the exact reverse resource order.

## Test/Build Signals
Build signals include successful compilation with DRM bridge, regulator, OF graph, SoC matching, DSS PLL, DSS clock, and DISPC APIs. Runtime signals include successful parsing of endpoint `data-lines`, output registration as `dpi.0`, `dpi.1`, or `dpi.2`, bridge attach with `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, accepted modes after clock fixup, adjusted mode clocks matching programmed DISPC dividers, regulator enable only on matching OMAP3-class SoCs, clean enable/disable cycles, and no manager enable failures or clock-source leaks after disable.
