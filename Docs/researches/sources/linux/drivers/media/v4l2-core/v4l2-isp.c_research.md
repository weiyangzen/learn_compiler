# Research: sources/linux/drivers/media/v4l2-core/v4l2-isp.c

## Purpose
This file provides generic validation helpers for V4L2 ISP parameter buffers. It checks that a videobuf2 payload contains a valid `struct v4l2_isp_params_buffer` header and a sequence of typed parameter blocks whose sizes and flags match driver-provided type metadata.

## Important APIs/data structures
- `v4l2_isp_params_validate_buffer_size()` validates that the first-plane payload size is no larger than the destination maximum and at least large enough for the ISP parameter-buffer header.
- `v4l2_isp_params_validate_buffer()` validates format version, header data size, and each block header inside the payload.
- `struct v4l2_isp_params_buffer` supplies `version`, `data_size`, and block data.
- `struct v4l2_isp_params_block_header` supplies per-block `type`, `size`, and flags.
- `struct v4l2_isp_params_block_type_info` supplies the expected size for each supported block type.

## Control flow
Size validation reads `vb2_get_plane_payload(vb, 0)`, rejects payloads larger than the caller-supplied maximum, and rejects payloads smaller than the parameter-buffer header.

Full validation first accepts only V0 and V1 parameter format versions, then verifies that `offsetof(struct v4l2_isp_params_buffer, data) + buffer->data_size` exactly equals the videobuf2 payload size. It then iterates through block data while enough bytes remain for a block header. Each block must have a type index below `num_block_types`, a size no larger than the remaining data, and flags that do not request both ENABLE and DISABLE. For normal blocks, `block->size` must match the type metadata size; for disabled blocks, a header-only block is also accepted. Any trailing bytes smaller than a block header cause failure.

## Dependencies
The file depends on V4L2 ISP public definitions, Linux device logging, bit definitions for flags, and videobuf2 core payload-size access.

## Integration points
ISP driver queueing paths can call these helpers before accepting userspace parameter buffers. The `max_size` value and block-type table are supplied by the concrete ISP driver, so this file provides the common ABI validation layer while leaving hardware-specific block definitions to drivers.

## Risks
The validator trusts the caller to pass a buffer pointer that maps to the same payload validated by VB2. The block iteration relies on each block size advancing the offset; zero-size blocks would fail only indirectly if their type expected size is nonzero, so type metadata should never define zero-size active blocks. Version handling currently accepts only the first format generation, with V0 and V1 treated as compatible.

## Test/build signals
Tests should cover payload too large/small, unsupported versions, header data-size mismatch, invalid block type, block size beyond remaining data, conflicting enable/disable flags, disabled header-only blocks, active block size mismatches, exact end-of-buffer success, and trailing bytes failure. Build coverage requires the V4L2 ISP header and videobuf2 core.
