# Research: sources/linux/include/media/drv-intf/exynos-fimc.h

## Purpose
This header defines shared Samsung S5P/Exynos FIMC camera-interface media contracts: input and bus enums, group IDs, format metadata, media pipeline operations, and video-entity wrappers.

## Important APIs/Data Structures
- `enum fimc_input` and `enum fimc_bus_type` describe parallel, MIPI CSI-2, LCD writeback, and ISP writeback paths.
- `fimc_input_is_parallel()` and `fimc_input_is_mipi_csi()` classify input IDs.
- `GRP_ID_*` macros identify media subdevice groups such as sensors, CSIS, FIMC, FLITE, and FIMC-IS.
- `struct fimc_source_info` describes source bus type, sensor bus type, polarity flags, and mux ID.
- `struct fimc_fmt` describes media-bus code, fourcc, driver color ID, plane counts, colorspace, depth, metadata planes, and format flags.
- `struct exynos_media_pipeline_ops`, `struct exynos_video_entity`, and `struct exynos_media_pipeline` model pipeline lifecycle callbacks and V4L2 video-device integration.
- `vdev_to_exynos_video_entity()` and `fimc_pipeline_call()` are helper macros for wrapper lookup and optional operation dispatch.

## Control Flow
Drivers build media pipelines from sensors, CSI receivers, FIMC blocks, and video nodes. A video node calls `fimc_pipeline_call()` to prepare, open, stream, close, or unprepare the containing pipeline if operations are present. Format negotiation uses `fimc_fmt` metadata and `fimc_source_info` to program bus and pixel handling.

## Dependencies
The header includes media entity, V4L2 device, and V4L2 mediabus headers. It depends on kernel errno values for `fimc_pipeline_call()` return paths.

## Integration Points
It is shared by Exynos media drivers that need common group IDs, source descriptions, pixel-format metadata, and pipeline operation dispatch. It integrates V4L2 video devices with media-controller pipelines through embedded `struct media_pipeline`.

## Risks
Some enum values alias writeback paths, so code must understand intended hardware equivalence. `fimc_pipeline_call()` uses variadic macro dispatch and returns `-ENOENT` or `-ENOIOCTLCMD` for missing pipeline or operations; callers must distinguish those from real operation failures. Format flags must be kept consistent with plane counts and hardware capabilities.

## Test/Build Signals
Build tests should compile all Exynos FIMC/CSIS/FLITE users. Runtime tests should open and stream camera and writeback pipelines, verify group matching, test format tables for multi-plane and compressed formats, and check pipeline operation error handling.
