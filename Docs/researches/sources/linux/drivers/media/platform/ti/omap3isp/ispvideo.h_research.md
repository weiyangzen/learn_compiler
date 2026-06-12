# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispvideo.h

## Purpose
`ispvideo.h` defines the generic video-node and pipeline abstractions shared by OMAP3 ISP modules. It is the interface between module-specific hardware drivers and the common V4L2/videobuf2 implementation in `ispvideo.c`.

## Important APIs/Data Structures
`struct isp_format_info` maps media-bus codes to related pixel formats and storage widths. `enum isp_pipeline_stream_state` and `enum isp_pipeline_state` define stream mode and readiness bits. `struct isp_pipeline` holds media-pipeline state, input/output video endpoints, enumerated entities, clock/rate constraints, frame numbering, error state, and external-source metadata. `struct isp_buffer` wraps a vb2 buffer with IRQ-list linkage and DMA address. `struct isp_video_operations` gives module drivers a `queue()` callback. `struct isp_video` and `struct isp_video_fh` hold video-device, format, queue, locking, and file-handle state.

## Control Flow
Inline helpers map a media entity back to an `isp_pipeline` and test whether the pipeline has all required stream, queue, and idle bits. Function declarations cover video initialization, registration, buffer completion, cancellation, resume, remote-pad lookup, and format-table lookup.

## Dependencies
The header includes Linux V4L2 media-bus types, media-entity APIs, V4L2 device/file-handle APIs, and videobuf2 V4L2 wrappers. It forward-declares ISP and V4L2 format structures used by the C implementation.

## Integration Points
Module drivers embed `struct isp_video` for each video node and set `ops->queue` when hardware must react to newly queued buffers. The ISP pipeline state is shared with subdevice interrupt handlers and stream-management code. Format helpers allow modules to translate between media-bus negotiation and video-node pixel formats.

## Risks
The readiness test in `isp_pipeline_ready()` assumes an exact bit pattern; adding pipeline states requires care. `struct isp_video` has multiple locks for format, streaming, vb2 queue, IRQ queue, and pipeline state, so callers must use the correct lock for each field. Frame number propagation is controlled by `do_propagation` and shared atomic counters.

## Test/Build Signals
Compilation of `ispvideo.c` and all module users validates type contracts. Runtime signals include successful video-device registration, media graph start/stop, queue callback dispatch, buffer completion, and correct media-bus to pixel-format lookup.
