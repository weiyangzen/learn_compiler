# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/venc.c

## Purpose
This file implements the OMAP VENC analog TV encoder as a DRM bridge/component and DSS output. It supports PAL and NTSC modes, composite or S-Video output, register programming from TRM tables, runtime PM, regulator and optional TV DAC clock control, debugfs dumps, and DT endpoint parsing.

## Important APIs/Data Structures
`struct venc_config` stores the full analog encoder register programming set for PAL/NTSC. `struct venc_device` owns platform/MMIO state, VDDA DAC regulator, DSS pointer, optional `tv_dac_clk`, current config/type/polarity, output, and bridge. Important functions are `venc_write_config()`, `venc_reset()`, `venc_power_on()`, `venc_power_off()`, `venc_get_videomode()`, `venc_bridge_funcs`, `venc_bind()/venc_unbind()`, `venc_probe()`, and `omap_venchw_driver`.

## Control Flow
Probe allocates the bridge/private object, detects whether the SoC requires `tv_dac_clk`, maps registers, gets VDDA, parses endpoint polarity/channels, enables runtime PM, initializes/registers the output, and adds a component. Bind reads the VENC revision under runtime PM and creates debugfs. Bridge mode validation only accepts known PAL/NTSC interlaced modes. Mode fixup normalizes the adjusted mode to the static PAL or NTSC modeline. Mode set chooses the matching register config and sets TV pclk to 13.5 MHz. Enable resets/programs VENC, configures DSS VENC output and DAC background, writes output control for composite/S-Video polarity, enables VDDA, and enables the manager. Disable powers down output, disables manager/regulator/runtime PM.

## Dependencies
It depends on Linux clocks, runtime PM, regulators, component framework, OF graph parsing, SoC matching, DRM bridge APIs, `omapdss.h`, and `dss.h`. It calls DSS helpers for VENC output selection, DAC power, debugfs, and manager enable/disable.

## Integration Points
The driver registers `omap_venchw_driver` for `ti,omap2-venc`, `ti,omap3-venc`, and `ti,omap4-venc`. `omap_drv.c` connects its registered `omap_dss_device` into a DRM pipeline. The bridge advertises modes through `get_modes`, attaches to a downstream bridge with no connector, and exposes VENC registers through DSS debugfs.

## Risks
Only PAL and NTSC interlaced modes are accepted. DT `ti,channels` must be 1 or 2; any other value fails probe. Runtime PM suspend/resume controls an optional clock only on matched SoCs. Register programming is table-driven and hardware-specific. Enable currently ignores the return value from `venc_power_on()` in the bridge callback, so failures may only appear in logs.

## Test/Build Signals
Build signals include successful compilation with runtime PM, component, DRM bridge, and SoC APIs. Runtime signals include probe/bind success, PAL/NTSC modes listed, mode validation rejecting unsupported modes, VENC revision/debugfs access, analog output on composite/S-Video, and correct runtime suspend/resume clock behavior.
