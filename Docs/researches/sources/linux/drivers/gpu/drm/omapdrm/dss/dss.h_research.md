# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/dss.h

## Purpose

`dss.h` is the private DSS subsystem header shared by OMAP display controller, DSI, HDMI, DPI, SDI, VENC, and PLL code. It defines subsystem logging macros, common bitfield helpers, DSS model and clock-source enums, PLL abstractions, LCD manager configuration, the core `struct dss_device`, and prototypes for DSS, DISPC, PLL, debugfs, and child-driver entry points.

## Important APIs/Data Structures

- Logging macros `DSSDBG`, `DSSERR`, `DSSINFO`, and `DSSWARN` add optional subsystem names.
- Bitfield helpers `FLD_MASK`, `FLD_VAL`, `FLD_GET`, and `FLD_MOD` are used throughout DSS/DSI/HDMI register programming.
- `enum dss_model`, `enum dss_clk_source`, `enum dss_pll_id`, and related enums define DSS hardware families and clock routing choices.
- `struct dss_pll_clock_info`, `struct dss_pll_hw`, `struct dss_pll_ops`, and `struct dss_pll` form the shared PLL abstraction used by DSI, HDMI, and video PLLs.
- `struct dss_device` is the shared DSS core state passed to child components.
- Large prototype groups expose runtime PM, debugfs, clock selection, SDI, DPI, DISPC manager/overlay/IRQ functions, and PLL calculation/programming helpers.

## Control Flow

This header does not contain executable driver flow except for small inline helpers and compile-time stubs. Its declarations shape how `dss.c`, `dsi.c`, HDMI files, DISPC, and other DSS components call each other during probe, bind, mode set, IRQ handling, debugfs dumps, and runtime PM.

## Dependencies

- Includes `linux/interrupt.h` and `omapdss.h`.
- References many Linux/DRM and local types without including all defining headers, relying on forward declarations for `struct dispc_device`, `struct seq_file`, `struct dss_debugfs_entry`, `struct platform_device`, `struct drm_color_lut`, and display structures from `omapdss.h`.
- Conditional prototypes/stubs depend on `CONFIG_OMAP2_DSS_DEBUGFS`, `CONFIG_OMAP2_DSS_DSI`, `CONFIG_OMAP2_DSS_DPI`, `CONFIG_OMAP2_DSS_SDI`, `CONFIG_OMAP2_DSS_VENC`, `CONFIG_OMAP4_DSS_HDMI`, and `CONFIG_OMAP5_DSS_HDMI`.

## Integration Points

- DSS child drivers use `dss_get_device()`, runtime PM wrappers, debugfs helpers, and clock-source selection functions.
- DSI and HDMI use the shared PLL definitions and `dss_pll_*` functions to calculate and program hardware PLLs.
- DISPC functions declared here provide the manager, overlay, IRQ, FIFO, and clock services consumed by DSI and HDMI output code.
- Platform driver externs are collected by `dss.c` for bulk driver registration.

## Risks

- This is a high-fanout private header; changing enums, structures, or bitfield macros can affect many hardware blocks at once.
- `struct dss_device` exposes mutable internal state directly to children, so ownership and locking are convention-based.
- PLL hardware fields encode bit positions and hardware limits; mismatches produce bad clocks rather than obvious compile failures.
- Stubs for disabled configurations return success in several cases, which can hide missing functionality unless call sites are configuration-aware.

## Test/Build Signals

- Build all relevant OMAP DSS configurations to exercise conditional prototypes and stubs.
- Compile warnings around incomplete types or enum mismatches are useful early signals for header changes.
- Runtime signals are indirect through successful DSS, DSI, HDMI, DPI, SDI, DISPC, and PLL behavior.
