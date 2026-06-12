# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/dispc.c

## Purpose
This file is the low-level OMAP Display Controller (DISPC) driver. It owns DISPC register access, runtime PM context save/restore, SoC feature selection, overlay programming, manager programming, scaling and clock calculations, IRQ handoff, debug dumps, and platform-driver/component binding.

## Important APIs/Data Structures
- `struct dispc_features` captures SoC-specific register field limits, pixel-clock limits, scaling calculators, FIFO count, and hardware quirks.
- The global `dispc` state stores platform device, MMIO base, IRQ routing state, clock rates, FIFO sizes/assignments, saved register context, selected feature table, runtime enabled flag, optional syscon polarity regmap, and a control-register spinlock.
- `mgr_desc[]` maps OMAP DSS managers to IRQ bits and field locations for enable, GO, TFT data lines, transparency, CPR, and FIFO handcheck.
- Exported overlay APIs include `dispc_ovl_check()`, `dispc_ovl_setup()`, `dispc_ovl_enable()`, `dispc_ovl_enabled()`, `dispc_ovl_set_channel_out()`, FIFO threshold helpers, and runtime PM helpers.
- Exported manager/IRQ APIs include `dispc_mgr_go()`, `dispc_mgr_go_busy()`, IRQ bit getters, `dispc_mgr_enable()`, `dispc_mgr_is_enabled()`, `dispc_mgr_setup()`, `dispc_mgr_set_lcd_config()`, `dispc_mgr_set_timings()`, IRQ status/enable accessors, and IRQ request/free.

## Control Flow
Component bind selects the DISPC feature table from `omapdss_get_version()`, maps MMIO resources, obtains the IRQ, optionally resolves the `syscon-pol` regmap, enables runtime PM, takes a runtime reference, applies initial hardware configuration, logs the revision, drops the runtime reference, initializes overlay managers, and registers debugfs register dumps.

Overlay setup first validates format support, address requirements, YUV width alignment, interlace field handling, and scaling constraints. It calculates predecimation and FIR tap selection, computes rotation/mirror offsets for TILER, DMA, or VRFB layouts, writes base addresses and increments, sets input/output size, scaling coefficients, color conversion, rotation attributes, z-order, alpha, and replication. The exported `dispc_ovl_check()` runs the same scaling validation without programming registers.

Manager setup writes default color, transparency key, alpha/z-order behavior, CPR coefficients, LCD timing registers, LCD config fields, and clock divisors. `dispc_div_calc()` searches legal LCD and pixel clock divisors within hardware limits and optional `CONFIG_FB_OMAP2_DSS_MIN_FCK_PER_PCK` constraints.

Runtime suspend marks DISPC disabled for IRQ filtering, synchronizes the IRQ, and saves register context. Runtime resume detects lost context through the load-mode field, reinitializes hardware if needed, restores saved context, and reenables IRQ handoff.

## Dependencies
- Linux platform, component, PM runtime, MMIO, clock, IRQ, DMA, seq-file, syscon/regmap, delay, and OF APIs.
- OMAP DSS public overlay, manager, timing, and color-mode structures.
- Internal feature helpers from `dss_features.h` and register offsets/macros from `dispc.h`.
- Scaling coefficient lookup from `dispc_coefs.c`.

## Integration Points
- Registered by `core.c` through `dispc_init_platform_driver()`.
- Used by `apply.c` to program overlay and manager state.
- Used by `dispc-compat.c` to request the IRQ and read/write IRQ status/enable registers.
- Provides debugfs register and clock dumping through `dss_debugfs_create_file()`.
- Initializes overlay managers after DISPC hardware bind.

## Risks
- The file directly programs many hardware register layouts with SoC-specific quirks; wrong feature selection can corrupt register programming.
- Scaling constraints are complex and depend on pclk/lclk/core clock relationships, predecimation, rotation type, and color format.
- Register context save/restore assumes the context array and known registers match the active SoC.
- IRQ handoff supports a single user handler; higher-level multiplexing must be initialized correctly.
- Many inline register helpers use `BUG()` on unsupported channels or planes, so invalid caller inputs can crash the kernel.

## Test and Build Signals
- Build validation should include OMAP2/3/4/5/DRA7-compatible configurations, with and without HDMI/DSI/DPI options, because feature-dependent code paths vary.
- Runtime bring-up signals include successful component bind, MMIO mapping, IRQ acquisition, revision logging, runtime PM transitions, and debugfs dumps.
- Functional tests should cover RGB and YUV overlays, NV12 UV addressing, scaling up/down, rotation/mirror modes, interlaced timings, manager timing programming, clock divisor search, IRQ handoff, suspend/resume context restore, and error handling from invalid overlay configurations.
