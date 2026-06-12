# Research: sources/linux/drivers/gpu/drm/gma500/oaktrail_crtc.c

## Purpose
Implements Oaktrail/MRST CRTC helper functions, including PLL selection, DPMS, mode programming, and framebuffer base programming for display pipes.

## Important APIs/Data Structures
Exports `oaktrail_helper_funcs`. Internal PLL data comes from `mrst_limits`, `oaktrail_m_converts`, and `gma_clock_t`. Main helpers are `oaktrail_crtc_dpms()`, `oaktrail_crtc_mode_set()`, and `oaktrail_pipe_set_base()`.

## Control Flow
DPMS delegates HDMI pipes to HDMI-specific logic; otherwise it powers the display island, enables/disables DPLL, pipe, and plane, then writes watermark values. Mode set detects attached encoder type, handles HDMI delegation, programs VGA disable, panel fitter/scaling, timings, framebuffer base, pipe/plane state, and PLL values based on core frequency or SDVO reference clock. Base set writes stride, pixel format, base offset, and surface address.

## Dependencies
Depends on DRM helper vtables, framebuffer/GEM helpers, `gma_display.h`, runtime power helpers, and VDC register macros.

## Integration Points
Referenced by `oaktrail_chip_ops.crtc_helper`. Uses `oaktrail_crtc_hdmi_mode_set()` and `oaktrail_crtc_hdmi_dpms()` for HDMI. Consumes `dev_priv->core_freq`, `regmap`, and encoder type mappings.

## Risks
Several hardware waits are fixed `udelay()` values rather than timeout loops. `mrst_limit()` can return NULL for unsupported types but mode set dereferences `limit`. SDVO `freq_error` logic returns true only for exact zero error, which may reject otherwise usable clocks.

## Test/Build Signals
Runtime signals include successful mode set on LVDS/SDVO/HDMI, stable DPMS cycling, correct framebuffer scanout, and no PLL failure log.
