# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/dss.h

## Purpose
This header is the private interface contract for the OMAP2 omapfb DSS subsystem. It centralizes logging macros, bitfield helpers, shared enums and data structures for clocks/PLLs/LCD manager config, and cross-file prototypes for DSS core, outputs, DISPC, managers, overlays, PLLs, and compatibility manager operations.

## Important APIs/Data Structures
Core bitfield helpers are `FLD_MASK`, `FLD_VAL`, `FLD_GET`, and `FLD_MOD`. Key enums include `omap_dss_clk_source`, `dss_io_pad_mode`, `dss_hdmi_venc_clk_source_select`, `dss_dsi_content_type`, and `dss_pll_id`.

Important structures are `dss_pll_clock_info`, `dss_pll_ops`, `dss_pll_hw`, `dss_pll`, `dispc_clock_info`, `dss_lcd_mgr_config`, and `dss_mgr_ops`. The header also declares subsystem init/uninit functions, runtime helpers, clock selection helpers, output driver hooks, DISPC manager/overlay helpers, VENC/HDMI init hooks, debugfs hooks, and generic PLL registration/calculation/write helpers.

## Control Flow
The header itself has no runtime control flow, but it defines the call graph used by the DSS subsystem. Platform initialization registers individual drivers, the DSS core binds children through component APIs, outputs call manager and DISPC helpers through these declarations, and PLL users calculate, enable, configure, and disable clocks through the shared PLL API.

Conditional inline stubs keep callers buildable when SDI, DSI, or DPI support is disabled. `dss_mgr_is_lcd()` provides a small inline channel classifier used by manager-related code.

## Dependencies
The header depends on Linux interrupt declarations, `struct seq_file`, `struct platform_device`, and public omapfb DSS types included by users before or through implementation files. Its prototypes tie together `dss.c`, `dpi.c`, `dsi.c`, HDMI drivers, DISPC, overlays, managers, VENC, SDI, debugfs, and PLL code.

## Integration Points
Every file in this work item either includes or is shaped by this header. `dpi.c`, `dsi.c`, `dss.c`, and `hdmi4.c` use the clock, manager, DISPC, PLL, and output prototypes declared here. `hdmi.h` embeds `struct dss_pll` and uses the bitfield helpers. Feature declarations from `dss_features.h` complement this header by providing SoC capability queries.

## Risks
Because this is a private subsystem header, signature changes have broad blast radius across omapfb DSS. The bitfield macros assume sensible `start >= end` inputs and use integer shifts directly. Many function declarations expose low-level ordering-sensitive hardware operations, so callers must pair runtime PM, PLL, manager, and output operations correctly. Conditional stubs can hide missing hardware support until runtime if callers do not check configuration assumptions.

## Test and Build Signals
The main signal is full omapfb DSS compilation across configurations with DPI, DSI, SDI, HDMI, VENC, debugfs, and IRQ stats toggled. Header changes should also be validated by building consumers that use manager ops, PLL ops, and output ops, since type or enum drift here will surface as widespread compile failures.
