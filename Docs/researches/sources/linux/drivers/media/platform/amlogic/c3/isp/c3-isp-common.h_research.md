# Research: sources/linux/drivers/media/platform/amlogic/c3/isp/c3-isp-common.h

## Purpose
This header defines shared constants, topology enums, buffer containers, device state structures, and cross-file function declarations for the Amlogic C3 ISP driver.

## Important APIs/Data Structures
Important constants include driver name, clock count, default/min/max dimensions, and DMA alignment. Topology enums define core pads, resizer IDs/pads, capture devices, and Y/UV planes. Key structures are `c3_isp_cap_format_info`, `c3_isp_cap_buffer`, `c3_isp_stats_buffer`, `c3_isp_params_buffer`, `c3_isp_dummy_buffer`, `c3_isp_core`, `c3_isp_resizer`, `c3_isp_stats`, `c3_isp_params`, `c3_isp_capture`, `c3_isp_info`, and `c3_isp_device`.

## Control Flow
The header does not execute logic, but it defines the shared object graph: one `c3_isp_device` owns the V4L2/media devices, pipeline, core subdev, three resizers, stats and params nodes, and three capture nodes. Function declarations describe lifecycle phases for core, resizers, captures, stats, and params plus ISR callbacks and register access.

## Dependencies
The header depends on clocks, media-device, videobuf2 core/V4L2, V4L2 device/subdev, and vb2 V4L2 buffer headers. It is included by capture and other ISP component files.

## Integration Points
`c3-isp-capture.c` uses the capture format, buffer, dummy-buffer, capture, resizer, and device structures. Unlisted sibling files implement device probing, register accessors, core/resizer registration, stats/params nodes, and their ISR/pre-config hooks using declarations here.

## Risks
This header is a cross-component ABI inside the driver; changing structure layout or enum values can break register mapping, media pad links, or ISR routing. Lock comments identify mutex and spinlock ownership and should stay accurate because capture/stats/params buffers are shared with interrupt context.

## Test/Build Signals
Build signals include successful compilation of all six `c3-isp` component objects. Runtime signals include media graph registration with expected pads, three capture devices, stats/params nodes, and ISR paths using the shared `frm_sequence` and buffer state safely.
