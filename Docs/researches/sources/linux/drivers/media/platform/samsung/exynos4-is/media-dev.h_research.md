# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/media-dev.h

## Purpose
This header defines the top-level FIMC media-device data model and helper interfaces shared by Exynos camera host components. It describes entity naming, pipeline indexing, sensor bookkeeping, clock wrappers, and graph helper functions.

## Important APIs/Data Structures
Key types are `enum fimc_subdev_index`, `struct fimc_pipeline`, `struct fimc_csis_info`, `struct fimc_camclk_info`, `struct fimc_sensor_info`, `struct cam_clk`, and `struct fimc_md`. Helper APIs include `fimc_md_set_camclk()`, `fimc_md_is_isp_available()`, `__fimc_md_get_subdev()`, graph lock/unlock helpers, and conversion helpers from hostdata, notifier, and media entity.

## Control Flow
The header has no standalone runtime flow, but it defines the pipeline subdevice index ordering used by `media-dev.c` for power and stream sequencing. It also defines how an `exynos_media_pipeline` is converted back to the FIMC-specific pipeline wrapper.

## Dependencies
It includes Linux clock, platform, mutex, OF, media-device, media-entity, V4L2 device/subdev, Exynos FIMC interface, and local FIMC, FIMC-LITE, and MIPI-CSIS headers.

## Integration Points
All video entities use `struct fimc_pipeline` through the generic Exynos media pipeline callbacks. `struct fimc_md` stores registered entities for link creation and pipeline discovery. Sensor information connects async-bound subdevices to bus and mux configuration consumed by host drivers.

## Risks
Array sizes are fixed by SoC limits, so device-tree parsing must reject excess sensors or entities. `fimc_md_is_isp_available()` is compiled differently under non-OF builds, affecting ISP topology creation. Graph helpers assume valid media-device pointers on video entities.

## Test/Build Signals
Builds with and without `CONFIG_OF` should compile. Runtime media topology should reflect `IDX_SENSOR`, `IDX_CSIS`, `IDX_FLITE`, `IDX_IS_ISP`, and `IDX_FIMC` placement in pipelines.
