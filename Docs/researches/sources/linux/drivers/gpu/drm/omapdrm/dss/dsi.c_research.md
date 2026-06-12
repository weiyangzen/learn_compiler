# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/dsi.c

## Purpose

`dsi.c` implements the OMAP DSS MIPI DSI host/encoder driver. It binds a DSI hardware block into the DSS component graph, registers a `mipi_dsi_host`, exposes a DRM bridge/output, programs the DSI PLL, PHY/ComplexIO lanes, protocol engine, virtual channels, DISPC timing, command-mode updates, video-mode streaming, TE handling, debugfs dumps, IRQ dispatch, and runtime PM transitions.

## Important APIs/Data Structures

- `struct dsi_data` is the central driver state: register bases, SoC data, IRQ tables, PLL state, lane configuration, MIPI host, DSS output, DRM bridge, TE GPIO state, clocks, regulators, command/video mode state, and cached timing calculations.
- `struct dsi_of_data`, `struct dsi_module_id_data`, and `enum dsi_quirks` encode OMAP3/4/5 hardware differences, module addresses, PLL limits, lane count behavior, and register quirks.
- `omap_dsi_host_ops` provides MIPI DSI host `attach`, `detach`, and `transfer` operations.
- `dsi_bridge_funcs` provides DRM bridge `attach`, `mode_valid`, `mode_set`, `enable`, and `disable` callbacks.
- `dsi_pll_ops` plugs the DSI PLL into the shared DSS PLL abstraction using `dsi_pll_enable`, `dsi_pll_disable`, and `dss_pll_write_config_type_a`.
- IRQ helper tables (`struct dsi_isr_tables`) support global, virtual-channel, and ComplexIO callback registration for local waits and error handling.

## Control Flow

- `dsi_probe()` allocates `struct dsi_data` with embedded bridge storage, maps `proto`, `phy`, and `pll` register windows, requests the shared DSI IRQ, gets the DSI regulator and clocks, identifies SoC/module data, resolves OMAP4/5 syscon pad control, enables runtime PM, parses endpoint lane wiring, registers the MIPI host, registers the omapdss output/bridge, and joins the component framework.
- `dsi_bind()` receives the parent `dss_device`, registers the DSI PLL, reads revision/line-buffer information under runtime PM, and creates debugfs files.
- Client attachment through `omap_dsi_host_attach()` records the `mipi_dsi_device`, determines command vs video mode from mode flags, optionally registers an external TE GPIO IRQ, stores pixel format and DSI clock ranges, and selects burst/pulse/event transfer mode.
- Display enable flows through `dsi_bridge_enable()`: cancel deferred disable work, lock the DSI bus, enable the interface if needed, configure DISPC/output, enable video mode when applicable, mark video enabled, then unlock.
- DSI hardware bring-up in `dsi_enable()` initializes IRQ masks, calls `dsi_init_dsi()`, enables the PLL, selects DSI clock source, enables VDD, initializes ComplexIO, computes protocol timings, sets LP clock divisor, configures FIFOs/protocol, and enables VC command/video paths.
- DSI transfers enter through `omap_dsi_host_transfer()`, opportunistically power up the DSI block for command transfers, then `_omap_dsi_host_transfer()` switches LP/HS mode and dispatches short writes, long writes, generic reads, or DCS reads. Writes are normally followed by BTA sync and RX FIFO validation.
- Command-mode frame updates use `dsi_update_all()` -> `dsi_update_channel()` -> `dsi_update_screen_dispc()`. The driver writes DCS long-write headers, starts DISPC update, waits for framedone, and optionally coordinates TE through internal DSI TE or external GPIO TE.
- Mode calculation flows through `dsi_bridge_mode_valid()`/`dsi_bridge_mode_set()`, using `__dsi_calc_config()`. Command mode uses rough pixel-clock targets in `dsi_cm_calc()`, while video mode uses `dsi_vm_calc()` plus `dsi_vm_calc_blanking()` to derive compatible PLL, DISPC, LP, and DSI blanking timings.

## Dependencies

- Linux platform, runtime PM, regulator, clock, GPIO, IRQ, workqueue, timer, regmap/syscon, OF graph, and component frameworks.
- DRM bridge and MIPI DSI APIs from `drm_bridge.h` and `drm_mipi_dsi.h`, plus MIPI packet/data-type helpers.
- OMAP DSS internals from `omapdss.h` and `dss.h`: DISPC manager setup, framedone handlers, clock source selection, PLL helpers, debugfs helpers, and output registration.
- Hardware register definitions and local data structures from `dsi.h`.

## Integration Points

- Parent DSS component master supplies `struct dss_device` to `dsi_bind()`.
- The MIPI DSI peripheral/panel attaches through `mipi_dsi_host_register()` and the host ops.
- The DRM pipeline sees the DSI block as a `drm_bridge` and `omap_dss_device` output connected to the next bridge.
- DISPC integration occurs through manager timing/configuration, update start, LCD clock source selection, and framedone callbacks.
- Shared DSS PLL infrastructure tracks the DSI PLL and clock calculation/write operations.
- OMAP4/5 pad muxing is done through syscon nodes named `omap4_padconf_global` or `omap5_padconf_global`.

## Risks

- Many paths rely on exact hardware timing loops, posted-write flushes, and 250 ms timeout workarounds; regressions may be hardware-only and hard to catch in normal build tests.
- `dsi_bus_is_locked()` inspects semaphore internals, which is fragile and mainly useful as an assertion.
- `BUG()`/`BUG_ON()` calls in FIFO, lane, and timing paths can turn malformed state into kernel crashes.
- Clock calculations use narrow assumptions and TODOs for client-provided clock limits; unsupported panels may fail mode validation or produce marginal timings.
- The command-mode update path acknowledges known framedone race/cancel limitations and cannot robustly cancel a stuck hardware transfer.
- OMAP4/5 syscon lookup by global node name is binding-sensitive and bypasses direct DT phandles.

## Test/Build Signals

- Compile coverage depends on `CONFIG_OMAP2_DSS_DSI` and the broader omapdrm/DSS build.
- Runtime smoke signals include successful DSI platform probe, MIPI host registration, client attach, debugfs `dsiN_regs`/`dsiN_clks`, valid bridge mode checks, and successful panel command transfers.
- Hardware validation should exercise command mode with and without external TE, video burst/pulse/event modes, LP and HS command transfers, DCS/generic reads, suspend/resume, and detach while deferred disable work is pending.
