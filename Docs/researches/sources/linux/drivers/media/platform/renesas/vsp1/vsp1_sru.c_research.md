# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_sru.c

## Purpose
`vsp1_sru.c` implements the Super Resolution Unit entity. The SRU can pass frames through or upscale by two in both dimensions, with a private intensity control that selects sharpening/upscale parameters.

## Important APIs/Data Structures
The public factory is `vsp1_sru_create()`. The local private control is `V4L2_CID_VSP1_SRU_INTENSITY`. `struct vsp1_sru_param` and `vsp1_sru_params[]` hold register parameter sets for six intensity levels. Entity callbacks include `sru_configure_stream()`, `sru_max_width()`, and `sru_partition()`. Subdev operations implement media bus code/frame-size enumeration and format setting.

## Control Flow
Sink format validation accepts ARGB or AYUV, clamps to 4..8190, and adjusts color space. Source format is forced to the sink code and either equals the sink size or becomes exactly 2x in both dimensions based on requested output area. Stream configuration selects RGB/YUV parameter bits, enables upscale mode when input and output widths differ, chooses the intensity parameter set, and writes SRU control registers. Partitioning halves the upstream window when 2x upscale is active and records the SRU partition.

## Dependencies
The file depends on VSP1 entity helpers, V4L2 subdev state helpers, control framework, display-list body writes, pipeline partition data, and SRU register macros.

## Integration Points
`vsp1_video.c` includes SRU in ordered entity traversal and consults `sru_max_width()` during partition table setup. Downstream partition propagation relies on `sru_partition()` adapting windows before earlier entities see them.

## Risks
The 2x decision is area-threshold based and not arbitrary scaling; unexpected userspace sizes may be rounded to pass-through. Intensity is used as an array index after subtracting one, so control bounds must remain aligned with the table. Partition overlap assumptions depend on `sru_max_width()` limits.

## Test/Build Signals
Build with VSP1 and V4L2 controls enabled. Runtime tests should set all intensity levels, request pass-through and 2x output, verify format propagation, stream partitioned Gen3+ frames, and confirm no invalid source sizes are exposed.
