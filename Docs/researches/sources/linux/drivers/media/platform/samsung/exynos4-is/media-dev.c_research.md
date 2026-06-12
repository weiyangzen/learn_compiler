# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/media-dev.c

## Purpose
This file implements the top-level S5P/Exynos4 FIMC media device. It discovers platform entities and external sensors, registers V4L2/media devices, creates media links, manages pipeline power and streaming order, exposes camera clocks, and coordinates async subdevice binding.

## Important APIs/Data Structures
The central object is `struct fimc_md`, containing the media device, V4L2 device, notifier, registered FIMC/FIMC-LITE/CSIS/FIMC-IS entities, sensors, clocks, and pipeline list. Pipeline behavior is implemented through `fimc_pipeline_ops`. Probe/remove are `fimc_md_probe()` and `fimc_md_remove()`. Async callbacks are `subdev_notifier_bound()` and `subdev_notifier_complete()`.

## Control Flow
Probe populates child platform devices, initializes media and V4L2 devices, gets clocks, registers platform entities, parses sensor endpoints, creates a sysfs mode attribute, registers a clock provider, and registers the async notifier. When sensors bind, hostdata and group IDs are set. Completion creates default media links, registers subdev nodes, and registers the media device. Pipeline open walks upstream entities, powers subdevices in ordered sequences, and enables writeback clocks if ISP is in the path. Streaming calls `s_stream` in order and unwinds on errors.

## Dependencies
It depends on OF graph parsing, V4L2 async and fwnode APIs, media-controller graph/link APIs, clocks, runtime PM, and entity structures from `fimc-core.h`, `fimc-lite.h`, `fimc-is.h`, and `mipi-csis.h`.

## Integration Points
It binds FIMC, FIMC-LITE, CSIS, ISP, and sensor subdevices into one media topology. It also supplies `fimc_pipeline_call()` targets used by video nodes when opening, closing, and streaming. Sensor hostdata drives bus selection in FIMC and FIMC-LITE register programming.

## Risks
The async sensor count is reused during parsing and binding, so notifier state must remain consistent. Link-notify modifies active pipelines during graph changes and must unwind cleanly. FIMC-IS sensor paths are detected partly by parent node name, which the code notes is fragile. Probe deferral depends on child platform drivers being ready.

## Test/Build Signals
Validation should cover device-tree parsing for MIPI and parallel sensors, module probe deferral, media graph link creation, subdev node registration, link reconfiguration while video nodes are open, clock-provider registration, and ISP-present versus ISP-absent builds.
