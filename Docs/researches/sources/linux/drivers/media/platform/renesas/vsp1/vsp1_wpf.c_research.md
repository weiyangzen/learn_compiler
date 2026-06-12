# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_wpf.c

## Purpose
`vsp1_wpf.c` implements the Write Pixel Formatter entity. It programs output memory format, stride, byte swapping, CSC, source selection, interrupts, writeback, flips/rotation, destination addresses, clipping, partition offsets, and WPF entity creation.

## Important APIs/Data Structures
Public APIs are `vsp1_wpf_create()` and `vsp1_wpf_stop()`. Internal control flow includes `vsp1_wpf_set_rotation()`, `vsp1_wpf_s_ctrl()`, `wpf_init_controls()`, `wpf_configure_stream()`, `wpf_configure_frame()`, `wpf_configure_partition()`, `wpf_max_width()`, and `wpf_partition()`. WPF uses `struct vsp1_rwpf` for format, memory, flip state, writeback, and display-list manager.

## Control Flow
Control initialization exposes vertical flip, horizontal flip, and rotation only when supported and only on WPF0. Rotation that swaps dimensions is blocked while buffers are allocated. Stream configuration writes output format/stride/swap/rotation memory settings, configures CSC if sink/source codes differ, selects RPF or virtual BRx sources, enables frame-end interrupt, and optionally chains a display list to disable one-shot writeback. Frame configuration promotes pending flip controls to active and writes `OUTFMT`. Partition configuration clips output size, skips memory addresses for display-only LIF pipelines, then computes destination plane addresses considering partition left, rotation, flips, subsampling, U/V swaps, and writeback reset.

## Dependencies
The file depends on VSP1 display-list helpers, RWPF shared subdev operations, video queue busy checks, pipeline state, and VI6 WPF/DPR register macros.

## Integration Points
`vsp1_video.c` uses WPF as pipeline output and display-list manager owner. `vsp1_pipe.c` calls `vsp1_wpf_stop()`. VSPX uses WPF0 as the fixed output path. Display pipelines use `writeback` to capture a single frame.

## Risks
Rotation/flipping address math is error-prone, especially with multi-plane subsampling and partitioned output. Writeback must be safely disabled after one frame; allocation failure intentionally disables it to avoid memory corruption. Direct register writes in stop bypass display lists.

## Test/Build Signals
Build with VSP1 WPF and V4L2 controls. Runtime tests should cover WPF0 and nonzero WPF instances, flip/rotation controls, RGB/YUV CSC, writeback, display-only LIF paths, partitioned frames, and stream stop interrupt masking.
