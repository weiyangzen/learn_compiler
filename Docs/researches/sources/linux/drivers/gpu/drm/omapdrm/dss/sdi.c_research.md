# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/sdi.c

## Purpose
This file implements the OMAP SDI output as a DRM bridge and DSS output. It parses SDI endpoint properties, calculates usable DSS/DISPC clocks, configures the LCD manager, controls the SDI regulator and DSS SDI block, and registers the output for DRM pipeline creation.

## Important APIs/Data Structures
The central object is `struct sdi_device`, containing the platform device, DSS pointer, `vdds_sdi` regulator, LCD manager config, pixel clock, datapair count, output, and bridge. `struct sdi_clk_calc_ctx` carries clock search state. Important functions include `sdi_calc_clock_div()`, `sdi_config_lcd_manager()`, `sdi_bridge_funcs`, `sdi_init_output()`, `sdi_init_port()`, and `sdi_uninit_port()`.

## Control Flow
`sdi_init_port()` allocates the bridge/private object, reads endpoint `datapairs`, gets `vdds_sdi`, and initializes/registers the output. Mode validation and fixup call `sdi_calc_clock_div()`, which repeatedly widens an acceptable pixel-clock range up to about plus/minus 1 MHz, using `dss_div_calc()` and `dispc_div_calc()` callbacks. Bridge enable enables the regulator and DISPC runtime PM, recalculates clock dividers, sets DSS fck, configures the LCD manager, writes DISPC divisors early for pck-free SDI PLL behavior, initializes/enables SDI, waits 2 ms, and enables the DSS manager. Disable reverses manager, SDI, DISPC runtime, and regulator state.

## Dependencies
It depends on DRM bridge APIs, Linux OF graph/property parsing, regulator APIs, `dss.h`, `omapdss.h`, DSS clock helpers, DISPC clock/runtime helpers, and DSS SDI control functions.

## Integration Points
The DSS core calls `sdi_init_port()` for an SDI port and stores the private object in `port->data`. The DRM driver discovers the registered `omap_dss_device`, creates an encoder/connector/CRTC pipeline, and bridge operations are invoked during atomic modesets.

## Risks
Clock search can fail for modes that cannot be produced from DSS fclk, and fixup can adjust the pixel clock. The early direct DISPC divisor write is a hardware workaround whose exact mechanism is not fully known. Enable error paths must unwind regulator and runtime PM state. Missing endpoint or datapairs property prevents useful output registration.

## Test/Build Signals
Build signals include successful compilation with SDI/DSS clock APIs. Runtime signals include valid DT datapairs parsing, mode validation returning `MODE_OK`, adjusted clock debug messages when needed, successful SDI enable, and clean disable without regulator/runtime imbalance.
