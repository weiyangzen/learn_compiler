# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_pipe.c

## Purpose
`vsp1_pipe.c` provides shared VSP1 pipeline logic: V4L2 pixel-format lookup, color-space normalization, pipeline lifecycle state transitions, frame-end dispatch, alpha propagation, and partition calculation. It is the common coordination layer used by video memory-to-memory pipelines, display/writeback pipelines, and VSPX single-shot flows.

## Important APIs/Data Structures
The central exported APIs are `vsp1_get_format_info()`, `vsp1_get_format_info_by_index()`, `vsp1_adjust_color_space()`, `vsp1_pipeline_init()`, `vsp1_pipeline_reset()`, `vsp1_pipeline_run()`, `vsp1_pipeline_stop()`, `vsp1_pipeline_ready()`, `vsp1_pipeline_frame_end()`, `vsp1_pipeline_propagate_alpha()`, and `vsp1_pipeline_calculate_partition()`. The file owns static `vsp1_format_info` tables for baseline formats, Gen2-only `VYUY`, and HSIT HSV formats. Hardware format constants and swap flags come from `vsp1_regs.h`, while pipeline members are declared in `vsp1_pipe.h`.

## Control Flow
Format lookup walks the base table, conditionally appending Gen2 and HSIT tables. Pipeline start requires `irqlock` and writes `VI6_CMD_STRCMD` only from the stopped state. Stop either resets WPF-backed display-list hardware for LIF pipelines or moves the state to stopping and waits up to 500 ms for frame-end completion. Frame-end handling lets the display-list manager determine completion, notifies statistics blocks and the registered pipeline callback, then increments the sequence. Partition calculation starts at the WPF sink size, adjusts the final slices to avoid undersized tails, and propagates the window backward through entity partition callbacks.

## Dependencies
This file depends on V4L2/media graph types, wait queues, spinlocks, display-list helpers, BRx/HGO/HGT/UDS helpers, WPF stop logic, and VSP1 register definitions. It assumes entity lists are ordered in processing order.

## Integration Points
`vsp1_video.c` builds and runs pipelines around these helpers. `vsp1_rpf.c`, `vsp1_wpf.c`, `vsp1_sru.c`, and `vsp1_uds.c` consume partition and alpha behavior. `vsp1_vspx.c` reuses pipeline initialization and single-partition calculation.

## Risks
Format-table ordering affects userspace enumeration ABI. Stop timeout handling is sensitive to interrupt delivery and display-list completion races. Partition math must preserve minimum hardware slice widths and entity ordering; wrong ordering can corrupt crops or memory offsets. Color-space defaults can affect RGB/YUV conversion if callers do not set CSC flags correctly.

## Test/Build Signals
Build coverage comes from compiling the VSP1 driver with media controller and V4L2 subdevice support. Runtime signals include successful stream-on/off, no 500 ms pipeline stop timeout, correct frame sequence increments, valid format enumeration, and correct output for multi-partition Gen3+ scaling/rotation cases.
