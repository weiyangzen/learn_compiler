# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/rkisp1-dev.c

## Purpose
This file is the RKISP1 platform driver. It describes supported SoC variants, parses sensor endpoints, manages media/V4L2 devices, registers all entities, creates media links, requests IRQs, initializes clocks/power domains/gasket resources, controls runtime PM, dispatches interrupts, and handles probe/remove.

## Important APIs/data structures
Important local data include `struct rkisp1_isr_data`, SoC `struct rkisp1_info` instances for PX30, RK3399, and i.MX8MP, OF match table entries, and clock-name arrays. Core functions include notifier callbacks, `rkisp1_subdev_notifier_register()`, runtime suspend/resume, `rkisp1_create_links()`, `rkisp1_entities_register()/unregister()`, `rkisp1_isr()`, `rkisp1_probe()`, and `rkisp1_remove()`.

## Control flow
Probe allocates `rkisp1_device`, chooses DMA mask from feature flags, maps registers, requests variant-specific IRQ handlers, initializes clocks and power domains, obtains i.MX8MP gasket regmap when needed, enables runtime PM, reads CIF ID, initializes media/V4L2 devices, optionally initializes CSI PHY, registers ISP/resizer/capture/stats/params/CSI entities, creates links, registers async sensor notifier, and initializes debugfs. Remove unwinds notifier, entities, CSI, debugfs, media/V4L2 devices, and runtime PM. Shared ISR handles capture first, then ISP, then CSI to preserve frame-sequence ordering.

## Dependencies
It depends on `rkisp1-common.h` and `rkisp1-csi.h`, plus Linux platform, OF graph, PM runtime/domain, clk, IRQ, syscon/regmap, pinctrl, and V4L2 async/media APIs.

## Integration points
It orchestrates all RKISP1 modules. Capture, ISP, and CSI ISR functions are called from requested IRQs. Entity registration functions are declared in `rkisp1-common.h`; some implementations are outside this listed subset but are linked by the Makefile.

## Risks
The local source contains duplicated assignments (`vep.bus_type` and `rk3399_isp_info.num_clocks`) that are harmless or compile-valid, but indicate source churn. Async endpoint parsing supports port 0 CSI-2 and port 1 parallel/BT656; invalid DT wiring blocks probe. Runtime PM disables IRQ handling via `irqs_enabled` and synchronizes shared IRQs, so ordering is safety-critical.

## Test/build signals
Build should cover all three compatible variants and debugfs on/off. Runtime tests should probe/remove each variant, bind multiple sensors, verify media graph links, exercise separate and shared IRQ layouts, suspend/resume while idle and streaming, and validate i.MX8MP power-domain/gasket paths.
