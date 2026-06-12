# Research: sources/linux/drivers/media/platform/ti/omap3isp/isp.c

## Purpose
Implements the OMAP3 ISP core platform driver. It owns hardware resource discovery, MMIO mapping, clocks and external camera clocks, IOMMU attachment, interrupt demultiplexing, media-device/V4L2 registration, async sensor binding, internal media links, pipeline stream control, runtime reference counting, context save/restore, and system PM coordination.

## Important APIs/data structures
- `isp_res_maps[]` maps ISP revisions to MMIO offsets and PHY type.
- `isp_reg_list[]` defines core registers saved/restored across power transitions.
- XCLK support uses `struct isp_xclk`, `clk_ops`, and OF clock provider callbacks for `cam_xclka` and `cam_xclkb`.
- Public core helpers include `omap3isp_flush()`, `omap3isp_configure_bridge()`, `omap3isp_hist_dma_done()`, `omap3isp_pipeline_set_stream()`, `omap3isp_pipeline_cancel_stream()`, `omap3isp_module_sync_idle()`, `omap3isp_module_sync_is_stopping()`, `omap3isp_sbl_enable/disable()`, `omap3isp_subclk_enable/disable()`, `omap3isp_get()`, and `omap3isp_put()`.
- Platform entry points are `isp_probe()`, `isp_remove()`, PM callbacks, OF match table, and `module_platform_driver(omap3isp_driver)`.

## Control flow
- Probe allocates `struct isp_device`, reads `ti,phy-type` and syscon data, initializes locks, sets DMA mask, obtains regulators, maps two top-level MMIO regions, gets clocks, temporarily enables interface clock to read revision, powers the ISP, resets it, registers XCLK providers, derives revision-specific sub-block MMIO bases, attaches IOMMU, requests IRQ, initializes all internal modules, registers media/V4L2 entities, creates internal links, initializes async notifier endpoints from device tree, registers the notifier, initializes core registers, and drops the runtime reference.
- OF endpoint parsing handles one parallel endpoint and serial endpoints for CSIPHY1/2, building `struct isp_async_subdev` entries with parsed parallel, CSI-2, CSI-1, or CCP2 bus configuration.
- Async notifier `bound` links each external sensor entity to the appropriate ISP input; `complete` initializes the crashed entity bitmap, registers subdev nodes, and registers the media device.
- The IRQ handler reads and clears IRQ0 status, handles SBL overflows, dispatches CSI2/CCP2/CCDC/preview/resizer/statistics/histogram events, and flushes posted writes.
- Pipeline enable walks upstream from the output video node, calls `s_stream` on internal and external subdevices, starts stats modules when CCDC starts, and refuses to start entities marked crashed. Pipeline disable walks the same chain, stops stats before CCDC, waits for modules to go idle, and marks stop failures or preview crashes.
- Runtime refs enable clocks and interrupts on first `omap3isp_get()` and save context, reset after failures, disable interrupts, and disable clocks on last `omap3isp_put()`.
- PM prepare stops active modules, disables interrupts, saves context, and optionally resets; suspend disables clocks; resume enables clocks; complete restores context, re-enables interrupts, and resumes pipelines.

## Dependencies
Depends on platform devices, OF/fwnode graph parsing, V4L2 async/media controller APIs, V4L2 fwnode helpers, clk framework, regulators, syscon/regmap, IRQ handling, OMAP IOMMU and optional ARM DMA IOMMU mapping, and all local ISP submodules listed in the Makefile.

## Integration points
Internal modules integrate through `isp_initialize_modules()`, entity registration, media links, ISR callbacks, subclock/SBL resource APIs, and context restore hooks. External camera sensors integrate through async fwnode matching and media links. Video nodes use `omap3isp_pipeline_set_stream()` and module sync helpers to coordinate streaming and buffer underrun behavior.

## Risks
Probe has many ordered resources, so error unwinding must keep XCLK, IOMMU, clocks, module cleanup, notifier cleanup, and entity cleanup balanced. Pipeline disable uses polling loops and marks hardware as crashed after timeouts; false positives can block later streams. Endpoint parsing tolerates absent or unsupported endpoints but leaves runtime usability dependent on correct DT graph data. Refcount and PM paths require strict `isp_mutex` discipline to avoid saving/restoring context while active users remain.

## Test/build signals
Build coverage requires `CONFIG_VIDEO_OMAP3` and all submodule objects. Probe logs the ISP revision, successful media device registration, and async subdevice completion. Runtime signals include valid media graph links, sensor binding, XCLK availability to sensors, successful stream start/stop across CCDC/preview/resizer/stat paths, IRQ-driven frame/stat callbacks, clean suspend/resume with active pipelines, and recovery after forced stop timeouts or SBL overflow tests.
