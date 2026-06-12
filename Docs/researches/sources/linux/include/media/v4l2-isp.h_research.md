# Research: sources/linux/include/media/v4l2-isp.h

## Purpose
`v4l2-isp.h` declares kernel helpers for generic V4L2 ISP parameters and statistics support. It focuses on validating extensible ISP parameter buffers submitted through videobuf2 before drivers consume them.

## Important APIs/Data Structures
`v4l2_isp_params_buffer_size(max_params_size)` computes the total allocation size for `struct v4l2_isp_params_buffer` plus its variable data array. `v4l2_isp_params_validate_buffer_size()` validates a vb2 buffer against a maximum size and verifies that it can hold at least one ISP configuration block. `struct v4l2_isp_params_block_type_info` records the expected size for each block type. `v4l2_isp_params_validate_buffer()` validates each block in a copied parameters buffer against type information.

## Control Flow
A driver receives a vb2 buffer in `.buf_prepare()`, calls `v4l2_isp_params_validate_buffer_size()`, copies the userspace-provided buffer to kernel-only memory, and then calls `v4l2_isp_params_validate_buffer()` with block type metadata. Only after both validation phases should the driver program hardware from the blocks.

## Dependencies
The header includes `linux/media/v4l2-isp.h` for userspace-visible ISP structures and forward-declares `struct device` and `struct vb2_buffer`.

## Integration Points
It integrates with videobuf2 queue preparation, V4L2 ISP parameter buffer ABI structures, and driver-specific block-type tables. It is a validation layer before hardware programming.

## Risks
The header explicitly warns drivers to copy buffer content into kernel-only memory after size validation to prevent userspace mutation before final validation. Incorrect `type_info` indexing or block sizes can make valid buffers fail or invalid buffers pass. The maximum size must match platform/hardware constraints.

## Test/Build Signals
Tests should cover too-small buffers, buffers exceeding max size, valid buffers with one and multiple blocks, unknown block types, wrong per-block sizes, and mutation-resistance by validating the copied buffer rather than live userspace-backed memory.
