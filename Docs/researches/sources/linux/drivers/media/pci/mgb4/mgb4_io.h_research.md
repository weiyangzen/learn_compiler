# Research: sources/linux/drivers/media/pci/mgb4/mgb4_io.h

## Purpose
`mgb4_io.h` provides shared video-buffer and format/timing helpers for MGB4 VIN/VOUT paths.

## Important APIs/Data Structures
It defines error constants, `MGB4_PERIOD`, `struct mgb4_frame_buffer` wrapping `vb2_v4l2_buffer`, `to_frame_buffer`, `has_yuv_and_timeperframe`, `has_yuv`, `has_timeperframe`, and `pixel_size`.

## Control Flow
VIN/VOUT queue code converts vb2 buffers to driver frame buffers, uses feature detection from video register values to decide supported formats/parameters, and calculates bytes per pixel from V4L2 DV timings.

## Dependencies
It depends on V4L2/videobuf2 types and MGB4 register access helpers.

## Integration Points
Included by video input and output implementations to keep buffer layout and pixel-size calculations consistent.

## Risks
Feature detection is based on register bits; wrong interpretation exposes unsupported formats or hides available capabilities. Pixel-size calculations affect buffer-size validation and DMA length.

## Test/Build Signals
Runtime signals include correct V4L2 format negotiation, buffer size validation, and successful DMA for RGB/YUV modes where supported.
