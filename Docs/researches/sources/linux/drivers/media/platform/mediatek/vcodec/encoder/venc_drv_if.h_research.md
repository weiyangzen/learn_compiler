# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/venc_drv_if.h

## Purpose

This header defines the public internal encoder backend API. It contains enums and structures that describe input formats, encode operations, parameter updates, frame buffers, and encode results shared between the V4L2 frontend, generic dispatch layer, and codec backends.

## Important APIs/Data Structures

- `enum venc_yuv_fmt` maps supported input YUV formats to firmware-visible values.
- `enum venc_start_opt` distinguishes sequence-header encode from normal frame encode.
- `enum venc_set_param_type` lists full configuration and dynamic controls such as force intra, bitrate, framerate, GOP size, intra period, skip frame, prepend header, and VP8 temporal scalability mode.
- `struct venc_enc_param` carries full or partial encoder settings.
- `struct venc_frame_info` carries firmware frame counters and frame type for extended encode messages.
- `struct venc_frm_buf` wraps input plane DMA buffers.
- `struct venc_done_result` returns bitstream size and keyframe status.
- `venc_if_init`, `venc_if_deinit`, `venc_if_set_param`, and `venc_if_encode` are the generic dispatch functions.

## Control Flow

- Frontend format and control state is translated into `venc_enc_param`.
- Stream start sends `VENC_SET_PARAM_ENC`; later queued controls send narrower parameter types.
- Worker encode calls `venc_if_encode()` with either header or frame option and receives a result to complete the capture buffer.
- Teardown calls `venc_if_deinit()`.

## Dependencies

- Includes `mtk_vcodec_enc_drv.h` for encoder context and common queue/memory types.
- The enum values are firmware-sensitive, as indicated by comments warning that order changes require VPU changes.
- Backend tables `venc_h264_if` and `venc_vp8_if` are declared here and defined in codec files.

## Integration Points

- Used by `mtk_vcodec_enc.c` to communicate with generic dispatch and by `venc_vpu_if.c` to populate firmware messages.
- `venc_yuv_fmt` values are derived from V4L2 raw output formats in the frontend.
- `venc_frame_info` is used by H.264 extended firmware messages for frame cadence and skip accounting.

## Risks

- Enum ordering is part of the AP/firmware ABI; inserting or reordering values can break firmware.
- Some parameter types intentionally pass NULL `venc_enc_param`, so backends must handle per-type expectations.
- `frm_rate` is an integer derived by division, so invalid or extreme timeperframe values in frontend code can affect firmware configuration.

## Test/Build Signals

- Build validates all frontend/backend uses of shared structs.
- Runtime control tests should verify each set-param type reaches firmware and affects subsequent frames as expected.
- ABI compatibility testing should compare enum values and message payload interpretation against firmware.
