# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/dsi.c

## Purpose
This file implements the OMAP DSS MIPI DSI host/output driver. It owns DSI protocol, PHY, and PLL register blocks; exposes DSI panel operations through omapdss; handles command and video mode timing calculations; manages virtual-channel packet I/O; configures lanes, FIFOs, ULPS, IRQs, and runtime PM; and registers DSI PLLs as DSS PLL providers.

## Important APIs/Data Structures
`struct dsi_data` is the central per-DSI-instance state. It stores register bases, module id, IRQ, clocks, PLL state, regulator state, four virtual-channel records, locks, ISR tables, update callbacks, TE/ULPS state, clock caches, line-buffer and lane information, active manager config, timings, pixel format, DSI mode, video-mode timing details, and the registered `omap_dss_device`.

Important supporting structures include `struct dsi_clk_calc_ctx` for command/video mode clock searches, `struct dsi_lp_clock_info`, `struct dsi_lane_config`, `struct dsi_isr_data`, `struct dsi_isr_tables`, `struct dsi_irq_stats`, and `struct dsi_module_id_data`. The exported omapdss operation table is `dsi_ops`, covering bus locking, enable/disable, high-speed toggling, pin configuration, config calculation, video output, updates, TE, virtual-channel allocation, DCS/generic reads and writes, BTA sync, and max RX packet size.

## Control Flow
Component bind allocates `dsi_data`, maps protocol/PHY/PLL resources, requests the shared IRQ, resolves `module_id` from OF compatible/address data or platform id, initializes virtual channels, gets clocks, registers the instance PLL, enables runtime PM, reads revision and lane capacity, registers the DSI output, parses OF lane pairs, populates child devices, and creates debugfs dumps.

`dsi_set_config()` is the main pre-enable configuration entry. It stores pixel format and mode, runs either command-mode (`dsi_cm_calc()`) or video-mode (`dsi_vm_calc()`) PLL/DISPC timing search, derives the DSI functional clock HSDIV, computes the low-power clock divisor, and saves user clock/timing structures. `dsi_display_enable()` requires the bus lock, runtime-resumes DSI, initializes IRQ masks, enables/configures the PLL, selects the DSS DSI clock source, initializes ComplexIO lanes, programs protocol timings, LP clock divisor, protocol registers, VCs, and the DSI interface. Disable synchronizes all VCs, optionally enters ULPS, disables VCs/interface, returns clock sources to DSS fck, powers down ComplexIO and PLL, and drops runtime PM.

Packet I/O switches a virtual channel to L4 for CPU-originated transfers, writes MIPI short or long packet headers/payloads, optionally sends BTA and waits for completion, and reads RX FIFO responses for DCS or generic protocols. Video output uses the VP source path, initializes DISPC manager settings, configures video packet datatype and word count for video mode, enables the manager, and later tears both DSI and DISPC state down. Command-mode screen updates configure TE size, register a framedone timeout, start a DISPC update, optionally wait for TE through BTA, and complete via framedone IRQ or timeout work.

IRQ handling reads and clears global, VC, and ComplexIO status, copies ISR tables under spinlock so handlers may unregister themselves, dispatches registered callbacks, records error bits, and optionally collects debug stats. Runtime suspend marks the interface disabled, synchronizes the IRQ, and releases DISPC runtime PM; resume reacquires DISPC and reenables IRQ handling.

## Dependencies
The file depends on `dss.h` for DSS register helpers, manager APIs, PLL APIs, DISPC APIs, runtime helpers, pad enable/disable, and debugfs hooks. It uses `dss_features.h` for SoC-specific DSI quirks and limits, `<video/mipi_display.h>` for packet types, `<video/omapfb_dss.h>` for omapdss interfaces, the regulator and clock frameworks, OF graph/platform population, component framework, workqueues, timers, semaphores, and PM runtime.

## Integration Points
The DSS master component binds DSI as a child component. DSI registers `OMAP_DSS_OUTPUT_DSI1` or `OMAP_DSS_OUTPUT_DSI2` outputs and a DSS PLL named `dsi0` or `dsi1`, which can be consumed by DSI itself and by DPI clocking. Downstream panel drivers call the `omapdss_dsi_ops` methods to lock the bus, configure lanes and clocks, allocate virtual channels, perform DCS/generic transactions, and enable command or video output. OF child device population lets panel devices live below the DSI host node.

## Risks
The file is timing and ordering sensitive: PLL power states, ComplexIO reset handshakes, LP/HS transitions, VC synchronization, and DISPC manager transitions all have timeout paths. Lane configuration accepts raw pin pairs and must match the SoC lane count and polarity rules. Virtual-channel ISR tables have only two slots per category, so additional users can hit `-EBUSY`. The command-mode update path has an explicit framedone race note around late interrupts after timeout. The source snapshot contains apparent syntax hazards such as an extra closing brace near `dsi_get_dsidev_from_id()`; normal compilation is the first line of defense.

## Test and Build Signals
Build with `CONFIG_FB_OMAP2_DSS_DSI`, OF, component support, regulators, clocks, MIPI display definitions, and optional IRQ stats/debugfs. Test signals include successful probe on OMAP3/4/5 compatible data, PLL registration, lane parsing from `lanes`, child panel population, DCS and generic short/long reads and writes, BTA timeout handling, TE enabled and disabled command-mode updates, video-mode enable with all supported pixel formats, ULPS entry/exit, runtime suspend/resume with IRQ synchronization, and debugfs register/IRQ dumps.
