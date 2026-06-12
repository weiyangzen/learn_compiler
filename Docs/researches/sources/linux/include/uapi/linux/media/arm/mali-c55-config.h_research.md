# Research: sources/linux/include/uapi/linux/media/arm/mali-c55-config.h

## Purpose
This header defines the Arm Mali-C55 ISP V4L2 userspace ABI for capability reporting, statistics buffers, and typed parameter blocks for exposure, white balance, gain, and mesh shading controls.

## Important APIs/data structures
- `V4L2_CID_MALI_C55_CAPABILITIES` and `MALI_C55_GPS_*` bits expose hardware pipeline capabilities such as WDR, compression, temporal/spatial noise reduction, local/global tone mapping, CNR, scaler, and downscale pipe.
- Statistics structs cover 1024-bin AE histograms, 5-bin AE histograms, AWB ratios, AF statistics, and a combined `struct mali_c55_stats_buffer`.
- `enum mali_c55_param_block_type` identifies sensor offset/preshading, AE histogram, AE weights, digital gain, AWB gains/config, mesh shading config, and mesh shading selection blocks.
- Parameter enums define AE tap points, skip modes, row/column offsets, histogram plane modes, AWB modes/tap points, and mesh alpha bank selection.
- Large fixed arrays such as `MALI_C55_MAX_ZONES` and `MALI_C55_NUM_MESH_SHADING_ELEMENTS` define hardware table sizes; `MALI_C55_PARAMS_MAX_SIZE` computes the maximum parameter payload.

## Control flow
Userspace queries capabilities, consumes ISP statistics buffers, computes control updates, and submits V4L2 ISP parameter blocks. The driver dispatches each block by type to the relevant Mali-C55 pipeline stage and uses enable/disable semantics from the generic ISP block header.

## Dependencies
The header depends on `linux/types.h`, `linux/v4l2-controls.h`, and `linux/media/v4l2-isp.h`.

## Integration points
It integrates with the Mali-C55 ISP driver, V4L2 control API, generic V4L2 ISP parameter block infrastructure, media-controller camera pipelines, and userspace 3A/ISP tuning libraries.

## Risks
The ABI contains many fixed-size hardware tables; incorrect sizes or alignment break buffer exchange. Capability bits must gate use of optional blocks. Histogram/tap/skip enum values must match hardware programming. Mesh shading arrays are large and should be validated for maximum parameter-buffer sizing.

## Test/build signals
Signals include UAPI compile checks, V4L2 control enumeration for capabilities, stats buffer size/layout tests, max parameter size tests, per-block validation tests, and camera pipeline tests exercising AE/AWB/AF and mesh shading updates.
