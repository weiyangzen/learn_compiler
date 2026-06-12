# Research: sources/linux/drivers/media/platform/rockchip/rkcif/rkcif-dev.c

## Purpose
This file is the Rockchip CIF platform driver. It binds OF compatibles to SoC match data, acquires MMIO/IRQ/clock/reset/GRF resources, creates media and V4L2 devices, manages async notifier links to upstream subdevices, registers DVP/MIPI capture entities, dispatches interrupts, and implements runtime PM.

## Important APIs/data structures
The central static data are clock-name arrays and `struct rkcif_match_data` instances for `rockchip,px30-vip` and `rockchip,rk3568-vicap`. Key functions are `rkcif_probe()`, `rkcif_remove()`, `rkcif_isr()`, runtime suspend/resume callbacks, and notifier callbacks `rkcif_notifier_bound()` and `rkcif_notifier_complete()`.

## Control flow
Probe allocates `struct rkcif_device`, matches SoC data, maps registers, requests a shared IRQ, acquires clocks and reset controls, optionally gets GRF, enables runtime PM, initializes/registers media and V4L2 devices, initializes the async notifier, registers DVP then MIPI entities, and registers the notifier. Bound notifier callbacks create fwnode links from remote sensors/bridges to interface sink pads. The shared ISR calls DVP then MIPI handlers and returns handled if either reports work. Runtime suspend resets CIF and disables clocks; resume enables clocks.

## Dependencies
This file depends on `rkcif-capture-dvp.h`, `rkcif-capture-mipi.h`, and `rkcif-common.h`. It uses Linux platform, OF graph, reset, clk, syscon/regmap, runtime PM, IRQ, and V4L2 async/media-controller APIs.

## Integration points
It is the owner of platform binding and resource lifetime. Capture modules register their media entities under the media/V4L2 devices initialized here. Interface async connections created in `rkcif-interface.c` are completed by notifier callbacks in this file.

## Risks
The local source contains an extra closing brace after `rkcif_register(rkcif)` in probe, likely a compile blocker. The shared IRQ path calls both DVP and MIPI handlers; handlers must be robust when their hardware block is absent or inactive. Runtime suspend resets CIF including IOMMU-related state, so sequencing around streaming and PM is sensitive.

## Test/build signals
Build should catch brace imbalance and missing symbols from capture modules. Runtime probe/remove tests should cover DVP-only PX30, RK3568 with MIPI and DVP, notifier binding, runtime suspend/resume, and shared IRQ behavior.
