# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/venc_drv_base.h

## Purpose

This header defines the common encoder backend vtable used by the MediaTek V4L2 encoder frontend. It is the codec-independent callback contract implemented by H.264 and VP8 backend files.

## Important APIs/Data Structures

- `struct venc_common_if` contains backend callbacks: `init`, `encode`, `set_param`, and `deinit`.
- `init()` creates a codec-specific backend handle from `struct mtk_vcodec_enc_ctx`.
- `encode()` performs header or frame encode using `enum venc_start_opt`, optional frame input, bitstream output memory, and `venc_done_result`.
- `set_param()` applies `enum venc_set_param_type` parameter updates.
- `deinit()` releases backend state and firmware resources.

## Control Flow

- `venc_if_init()` selects a `venc_common_if` table and calls `init()`.
- Stream start and per-buffer control changes call `set_param()`.
- The mem2mem worker calls `encode()` for sequence headers and frames.
- Stream stop or context release calls `deinit()`.

## Dependencies

- Includes encoder driver state from `mtk_vcodec_enc_drv.h`.
- Includes public encoder parameter types from `venc_drv_if.h`.
- Implementations are provided by codec backend files under `venc/`.

## Integration Points

- Allows `mtk_vcodec_enc.c` to be codec-agnostic after capture format selects a backend.
- H.264 and VP8 expose `venc_h264_if` and `venc_vp8_if` matching this structure.
- The generic dispatch layer wraps these callbacks with hardware mutex, PM, clocks, and current-context setup.

## Risks

- The backend handle is an untyped `void *`; wrong pairing of backend table and handle would fail at runtime.
- Callback return codes drive V4L2 buffer state and abort handling, so backends must report errors consistently.
- `set_param()` permits NULL input for some parameter types, requiring backend-specific validation.

## Test/Build Signals

- Build catches missing or incompatible backend table definitions.
- Runtime tests should verify both H.264 and VP8 can initialize, set parameters, encode, and deinitialize through the same wrapper API.
