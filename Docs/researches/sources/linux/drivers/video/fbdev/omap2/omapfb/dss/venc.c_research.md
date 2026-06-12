# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/venc.c

## Purpose
This file implements the OMAP analog TV encoder (VENC) output driver. It contains PAL/NTSC timing and register tables, controls VENC power/runtime/regulator/clock state, configures composite or S-Video output, exposes analog TV operations, registers a DSS output, and provides debugfs register dumping.

## Important APIs/data structures
Public exports include `omap_dss_pal_timings`, `omap_dss_ntsc_timings`, `venc_init_platform_driver()`, and `venc_uninit_platform_driver()`. Internal state is the singleton `venc`, holding platform device, base address, mutex, WSS data, DAC regulator, optional `tv_dac_clk`, timings, VENC type, polarity flag, and output device. `struct venc_config` stores full hardware register sets for PAL and NTSC. `struct omapdss_atv_ops venc_ops` exposes connect, disconnect, enable, disable, timing, type, polarity, and WSS callbacks.

## Control flow
Bind maps the VENC register resource, gets optional clocks, enables runtime PM, reads revision, parses DT endpoint properties, creates debugfs, and registers output `venc.0`. Timing set accepts PAL or NTSC only and sets TV pclk to 13.5 MHz. Enable locks the VENC mutex, checks manager presence, runtime-resumes VENC, resets hardware, writes the PAL/NTSC config table plus WSS data, configures DSS VENC output and DAC power, writes output-control bits for composite/S-Video and polarity, sets manager timings, enables DAC regulator, and enables the manager. Disable clears output control/DAC power, disables manager, regulator, and runtime PM. WSS writes update `VENC_BSTAMP_WSS_DATA` while runtime active.

## Dependencies
The file depends on `dss.h`, `dss_features.h`, Linux component/platform/PM runtime/regulator/clock/OF graph APIs, and output/manager APIs. Runtime suspend/resume coordinates with DISPC runtime and optional `tv_dac_clk`.

## Integration points
The driver registers an output with id `OMAP_DSS_OUTPUT_VENC`, type `OMAP_DISPLAY_TYPE_VENC`, and channel `OMAP_DSS_CHANNEL_DIGIT`. It connects through the common output/manager layer, contributes a `"venc"` debugfs dump, and supplies PAL/NTSC timing constants to other modules.

## Risks
Only exact `memcmp()` matches to PAL/NTSC timing structs are accepted; small timing differences fail. `venc_timings_to_config()` calls `BUG()` if invoked with invalid timings. `venc_probe_of()` returns `0` even on some invalid endpoint data after logging, so bad DT channel data may not fail probe as expected. WSS data is inverted due to hardware config and must remain consistent with `VENC_L21__WC_CTL`. Global singleton design excludes multiple VENC instances.

## Test/build signals
Build requires analog TV DSS types and component/PM runtime support. Runtime signals include successful VENC ioremap, revision read, regulator acquisition, manager connect, PAL/NTSC enable, composite/S-Video channel behavior, WSS read/write, and debugfs register dumps. Logs include reset failure, missing VDDA_DAC regulator, missing `tv_dac_clk`, invalid DT channel property, and no manager on enable.
