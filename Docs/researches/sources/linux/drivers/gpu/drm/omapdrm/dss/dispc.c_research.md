# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/dispc.c

## Purpose
This file implements the OMAP Display Controller (DISPC) programming layer for the omapdrm DSS driver. It owns register access, SoC feature tables, overlay setup, display-manager setup, scaling and color-conversion programming, FIFO and MFLAG setup, clock divider calculation, interrupt delegation, gamma-table handling, runtime PM context save/restore, debugfs register dumps, and platform/component binding for the DISPC hardware block.

## Important APIs/Data Structures
- `struct dispc_device` is the runtime DISPC instance: platform device, MMIO base, parent `struct dss_device`, IRQ/user handler state, clock rates, FIFO assignment, saved register context, gamma tables, feature descriptor, runtime-enabled state, and optional `syscon-pol` regmap.
- `struct dispc_features` describes SoC-specific limits and behavior, including timing bit ranges, maximum manager/overlay sizes, pixel-clock limits, scaler callbacks, FIFO counts, feature IDs, register fields, overlay capabilities, color-mode tables, writeback support, gamma quirks, and errata/workaround flags.
- `mgr_desc[]` maps OMAP manager channels to names, IRQ bits, gamma-table layout, and manager register fields.
- Overlay-facing APIs include `dispc_ovl_setup()`, `dispc_ovl_enable()`, `dispc_ovl_get_caps()`, `dispc_ovl_get_max_size()`, `dispc_ovl_color_mode_supported()`, `dispc_ovl_get_color_modes()`, `dispc_ovl_set_fifo_threshold()`, and `dispc_ovl_compute_fifo_thresholds()`.
- Manager-facing APIs include `dispc_mgr_setup()`, `dispc_mgr_set_lcd_config()`, `dispc_mgr_check_timings()`, `dispc_mgr_set_timings()`, `dispc_mgr_enable()`, `dispc_mgr_go()`, `dispc_mgr_go_busy()`, IRQ helper getters, and gamma helpers.
- Clock and IRQ APIs include `dispc_calc_clock_rates()`, `dispc_div_calc()`, `dispc_mgr_set_clock_div()`, `dispc_set_tv_pclk()`, `dispc_request_irq()`, `dispc_free_irq()`, `dispc_read_irqstatus()`, `dispc_clear_irqstatus()`, and `dispc_write_irqenable()`.

## Control Flow
Binding allocates `struct dispc_device`, chooses the feature table from SoC matching or device-tree match data, initializes the gamma errata buffer when needed, maps MMIO, gets the IRQ, optionally resolves `syscon-pol`, allocates gamma tables, enables runtime PM, performs initial hardware setup, records the revision, stores `dss->dispc`, and creates the debugfs register dump.

Initial hardware setup configures core clock division where supported, selects gamma-table mode, enables function gating or TV gamma behavior, sets load mode to frame-only, initializes FIFO sizes and assignments, programs burst size, enables z-order behavior, applies smart-standby workarounds, and initializes MFLAG thresholds on supported hardware.

Overlay setup starts by routing the plane to the requested manager, validating framebuffer address and format support, adjusting interlaced dimensions, calculating scaler/predecimation parameters with the SoC-specific scaler callback, fixing YUV width alignment, calculating field offsets and row/pixel increments, programming base addresses, format, burst type, size, scaling coefficients, CSC, rotation attributes, z-order, alpha, and replication. GFX bypasses the video scaler path; writeback uses adjusted clock and sizing behavior.

Manager setup programs default color, transparency keying, alpha fixed z-order, CPR coefficients, LCD pad mode, stall/fifo handcheck flags, clock divisors, data-line width, LCD enable polarity, TFT mode, timings, polarity, optional `syscon-pol` bits, and manager size. Timing checks enforce manager size, pixel-clock limits, LCD timing field ranges, and disallow LCD interlace in the current implementation.

Runtime suspend marks DISPC disabled for the IRQ wrapper, waits for in-flight IRQ handling, and saves relevant common, manager, overlay, coefficient, UV, and clock registers. Runtime resume detects context loss through the load-mode field, reinitializes hardware, runs the gamma i734 workaround if applicable, restores saved context and gamma tables, then marks the controller enabled.

## Dependencies
The implementation depends on Linux platform, component, PM runtime, IRQ, DMA, regmap/syscon, device-tree, SoC matching, debugfs/seq_file, and raw MMIO helpers. It depends on DRM fourcc, blend, rotation, and color LUT definitions for overlay formats, alpha, CSC, and gamma. It integrates tightly with `dss_device`, DSS clock and PLL helpers, `omapdss.h` channel/plane/config structures, and register-address helpers from `dispc.h`. Scaling coefficients are supplied by `dispc_ovl_get_scale_coef()` in `dispc_coefs.c`.

## Integration Points
This file is the low-level service provider for the rest of omapdrm DSS. DPI, DSI, HDMI, SDI, VENC, and output/manager code use its manager, clock, runtime, and IRQ helpers through `dss->dispc`. DRM plane code feeds `struct omap_overlay_info` into `dispc_ovl_setup()`. Bridge/output code feeds LCD manager configuration and `struct videomode` into the manager APIs. The platform driver `omap_dispchw_driver` joins the DSS component graph and exposes DISPC through `dss->dispc`.

## Risks
Register layout is highly SoC-dependent; the feature table, register field table, plane/channel enum, and helper offsets must remain consistent or writes can target the wrong bitfields. Several invalid paths use `BUG()` or `BUG_ON()`, so callers must validate planes, channels, data-line widths, formats, and scaler capability before invoking low-level helpers. Scaling calculations mix pixel clocks, line clocks, display blanking, decimation, interlace, rotation, and format-specific constraints; small changes can create underflows, sync loss, or rejected modes. Context restore order is delicate because manager enable bits and IRQ enable are restored last to avoid premature scanout or interrupts. The i734 gamma workaround temporarily gates LCD1 outputs and busy-waits for framedone, so regressions can affect resume latency or visible output. FIFO/MFLAG tuning includes documented workarounds and hardware heuristics, making bandwidth regressions likely if thresholds are changed without hardware testing.

## Test/Build Signals
Build signals include successful compilation of omapdrm DSS with DRM fourcc/color management, PM runtime, component, regmap/syscon, and DMA APIs available. Runtime signals include DISPC revision logging during bind, successful creation of the `dispc` debugfs file, valid register dumps/clocks while runtime PM is active, successful mode validation through `dispc_mgr_check_timings()`, no sync-lost or underflow IRQs during scaling/rotation/YUV scanout, gamma tables restored after suspend/resume, correct writeback operation on OMAP4+ feature tables, and clean component unbind with gamma errata buffer release.
