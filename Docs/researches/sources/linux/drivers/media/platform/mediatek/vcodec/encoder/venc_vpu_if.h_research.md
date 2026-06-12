# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/venc_vpu_if.h

## Purpose

This header declares the encoder firmware interface object and operations used by MediaTek H.264 and VP8 backends. It captures per-instance firmware communication state and exposes init, parameter, encode, and deinit helpers.

## Important APIs/Data Structures

- `struct venc_vpu_inst` contains the wait queue, signaled/failure flags, firmware encode state, bitstream size, keyframe flag, firmware instance address, shared VSI pointer, IPI id, and encoder context.
- `vpu_enc_init()` initializes firmware resources and maps the shared VSI.
- `vpu_enc_set_param()` sends a `venc_set_param_type` and optional `venc_enc_param` to firmware.
- `vpu_enc_encode()` sends encode commands with bitstream mode, optional input frame buffers, output bitstream buffer, and optional frame info.
- `vpu_enc_deinit()` releases firmware-side encoder resources.

## Control Flow

- Codec backends populate `id` and `ctx`, then call init.
- Stream configuration and dynamic control changes call set-param.
- Header/frame encode calls `vpu_enc_encode()` and then backend code waits for hardware IRQ or handles firmware-only skip results.
- Backend teardown calls deinit and frees AP-side allocations.

## Dependencies

- Includes `venc_drv_if.h` for parameter, frame buffer, and result types.
- Implementation relies on firmware helpers and encoder context definitions from MediaTek common code.
- Message formats are defined in `venc_ipi_msg.h`.

## Integration Points

- Embedded by `venc_h264_inst` and `venc_vp8_inst`.
- Carries firmware-returned fields consumed by backend encode completion logic.
- Shares `ctx->vpu_inst` with the ack validation path.

## Risks

- `vsi` is only valid after successful init ack mapping.
- The state fields are updated asynchronously by IPI acknowledgement handling and then consumed by encode paths.
- Lifetime must extend until no firmware acknowledgement can reference the AP instance pointer.

## Test/Build Signals

- Build validates H.264/VP8 backends against the declared helper functions.
- Runtime signals include valid VSI mapping, correct keyframe/size state after encode, and clean deinit acknowledgement.
