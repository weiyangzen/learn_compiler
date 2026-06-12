# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/Kconfig

## Purpose
This Kconfig file defines the build-time options for the OMAP2 fbdev Display Subsystem. It gates the core DSS module, early boot initialization helper, debug features, IRQ statistics, supported display outputs, HDMI common support, and a scaling clock-ratio tuning parameter.

## Important APIs/Data Structures
- `FB_OMAP2_DSS_INIT` is a hidden bool selected by the main DSS option to include early DSS boot initialization support.
- `FB_OMAP2_DSS` is the main tristate and selects `VIDEOMODE_HELPERS`, `FB_OMAP2_DSS_INIT`, and `HDMI`.
- `FB_OMAP2_DSS_DEBUG`, `FB_OMAP2_DSS_DEBUGFS`, and `FB_OMAP2_DSS_COLLECT_IRQ_STATS` enable extra logging, debugfs files, and interrupt statistics.
- `FB_OMAP2_DSS_DPI`, `FB_OMAP2_DSS_VENC`, `FB_OMAP4_DSS_HDMI`, `FB_OMAP5_DSS_HDMI`, `FB_OMAP2_DSS_SDI`, and `FB_OMAP2_DSS_DSI` gate transport/output drivers.
- `FB_OMAP2_DSS_MIN_FCK_PER_PCK` is an integer constraint used by DISPC clock/scaling code.
- `FB_OMAP2_DSS_SLEEP_AFTER_VENC_RESET` preserves a board workaround for VENC reset timing.

## Control Flow
The configuration flow starts with the main `FB_OMAP2_DSS` option. When enabled, it pulls in shared dependencies and allows subordinate output features to be selected. HDMI support is split into hidden common support plus OMAP4 and OMAP5 front-end options. Debugfs and IRQ statistics are layered: IRQ statistics require debugfs, and debugfs requires `DEBUG_FS`.

The defaults make DPI, VENC, and the VENC reset sleep workaround enabled when the containing menu exposes these options, while SDI and DSI require explicit selection.

## Dependencies
- The file depends on the surrounding fbdev/OMAP Kconfig hierarchy to present `FB_OMAP2_DSS`.
- `DEBUG_FS` gates DSS debugfs support.
- `VIDEOMODE_HELPERS` and `HDMI` are selected by the main DSS option.
- The corresponding Makefile consumes these config symbols to include or exclude DSS objects.

## Integration Points
- `CONFIG_FB_OMAP2_DSS_DEBUG` contributes `-DDEBUG` in the DSS Makefile.
- Output symbols directly control object inclusion for `dpi.o`, `venc.o`, `sdi.o`, `dsi.o`, HDMI common files, and HDMI core variants.
- `CONFIG_FB_OMAP2_DSS_MIN_FCK_PER_PCK` is read in DISPC divider/scaling calculations.
- `CONFIG_FB_OMAP2_DSS_COLLECT_IRQ_STATS` enables statistics code in the DISPC compatibility IRQ layer.

## Risks
- The main `FB_OMAP2_DSS` option has no prompt in this file, so user visibility and dependency correctness rely on the parent Kconfig.
- `select HDMI` can force HDMI core support even for configurations that only need non-HDMI DSS outputs.
- Default-enabled output blocks can increase build size and probe surface on platforms that do not use them.
- A nonzero minimum FCK/PCK ratio can make otherwise valid modes fail clock selection.

## Test and Build Signals
- Config testing should verify object inclusion for each output symbol and the hidden `FB_OMAP2_DSS_HDMI_COMMON` selection from OMAP4/OMAP5 HDMI.
- Build signals include successful compilation with minimal DSS, with all outputs enabled, and with debugfs/IRQ statistics enabled.
- Runtime-facing signals from this file are indirect: debugfs files appear only when debugfs options are enabled, and DISPC scaling behavior changes when the min FCK/PCK value is nonzero.
