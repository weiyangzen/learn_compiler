# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_uds.c

## Purpose
`vsp1_uds.c` implements the Up/Down Scaler entity. It validates scaler formats, computes scaling ratios and passband widths, programs UDS stream and partition registers, and handles fixed alpha output when alpha scaling is disabled.

## Important APIs/Data Structures
The public APIs are `vsp1_uds_create()` and `vsp1_uds_set_alpha()`. Internal helpers include `uds_output_size()`, `uds_output_limits()`, `uds_passband_width()`, and `uds_compute_ratio()`. Entity callbacks are `uds_configure_stream()`, `uds_configure_partition()`, `uds_max_width()`, and `uds_partition()`. `struct vsp1_uds` carries the generic entity and `scale_alpha` flag.

## Control Flow
Format setting clamps sink sizes to 4..8190 and forces source format code/colorimetry to match the sink while clamping source dimensions to hardware-derived scaling limits. Stream configuration computes U4.12 horizontal and vertical ratios, disables multi-tap filtering when alpha scaling conflicts with strong downscale, writes control/passband/scale registers, and optionally enables alpha scaling. Partition configuration writes input and output clip sizes. Partition propagation maps downstream source windows back to sink-space windows using input/output ratios.

## Dependencies
The file depends on V4L2 subdev state helpers, VSP1 entity helpers, display-list body writes, pipeline partition structures, and UDS register macros. `vsp1_pipeline_propagate_alpha()` in `vsp1_pipe.c` calls `vsp1_uds_set_alpha()`.

## Integration Points
`vsp1_video.c` sets `uds->scale_alpha` during pipeline setup based on whether BRU/BRS or alpha-capable RPF feeds the UDS. Partition table setup consults `uds_max_width()`. RPF frame configuration can propagate fixed alpha to UDS.

## Risks
`uds_compute_ratio()` is explicitly approximate. Partition scaling uses integer division and can lose pixels at slice boundaries if assumptions change. Multi-tap/alpha restrictions are hardware-specific. Source format conversion is not supported, so callers must route CSC elsewhere.

## Test/Build Signals
Build with VSP1 scaler support. Runtime tests should cover upscaling, downscaling, strong downscale with alpha, RGB and YUV formats, partitioned frames, and alpha propagation through pipelines with and without BRU/BRS.
