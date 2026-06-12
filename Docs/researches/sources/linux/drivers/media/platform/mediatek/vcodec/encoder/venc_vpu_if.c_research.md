# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/venc_vpu_if.c

## Purpose

This file implements the encoder-side firmware communication wrapper for MediaTek VPU/SCP. It registers encoder IPI handlers, sends init/set-param/encode/deinit messages, maps shared firmware VSI memory, handles firmware acknowledgements, and chooses legacy, extended, or 34-bit encode message formats.

## Important APIs/Data Structures

- `vpu_enc_init()`, `vpu_enc_set_param()`, `vpu_enc_encode()`, and `vpu_enc_deinit()` are the exported firmware operations used by encoder backends.
- `vpu_enc_ipi_handler()` validates acknowledgement messages, checks that the AP instance still belongs to a live encoder context, records failure, and dispatches init/encode ack handling.
- `handle_enc_init_msg()` stores firmware instance address, maps VSI memory, and validates firmware ABI for non-MT8173 firmware.
- `handle_enc_encode_msg()` stores encode state, bitstream size, and keyframe flag in `venc_vpu_inst`.
- `vpu_enc_encode_32bits()` and `vpu_enc_encode_34bits()` build address-width-specific encode payloads.

## Control Flow

- Init initializes wait state, stores the VPU instance in `ctx->vpu_inst`, registers the IPI channel, sends `AP_IPIMSG_ENC_INIT`, and validates mapped VSI.
- Parameter setting builds either base or extended set-param messages. Full encode parameters may include crop and macroblock metadata for extended firmware, while dynamic controls carry one value or no data.
- Encode validates 16-byte input DMA alignment, fills input/output addresses and optional `venc_frame_info`, sends the appropriate message, and leaves result fields populated from the ack.
- Deinit sends `AP_IPIMSG_ENC_DEINIT`.

## Dependencies

- Encoder message ABI from `venc_ipi_msg.h`.
- MediaTek firmware helpers for IPI register/send, DM address mapping, and firmware type.
- Encoder device context list under `dev_ctx_lock` for AP instance validation.
- SoC pdata flags accessed through `MTK_ENC_CTX_IS_EXT()` and `MTK_ENC_IOVA_IS_34BIT()`.

## Integration Points

- Embedded in H.264 and VP8 backend instances as `struct venc_vpu_inst`.
- Receives command IDs selected by codec backends, such as H.264 SPS/PPS/frame modes or VP8 frame mode.
- Firmware-returned `state`, `bs_size`, and `is_key_frm` are consumed by codec backend encode completion logic.

## Risks

- Basic encode messages truncate DMA addresses to 32 bits; correct 34-bit pdata selection is mandatory on wider IOVA SoCs.
- Input plane addresses must be 16-byte aligned or encode fails before firmware.
- Firmware ack uses an AP pointer cast through a 64-bit field; validation against `ctx_list` is essential for lifetime safety.
- `vpu_enc_send_msg()` maps any nonzero firmware failure to `-EINVAL`, losing specific firmware error detail.
- Extended parameter payload support is partial; unsupported set-param ids return `-EINVAL`.

## Test/Build Signals

- Build validates all message format variants.
- Runtime tests should cover init ABI validation, dynamic parameter updates, 32-bit and 34-bit encode paths, alignment failure, firmware failure ack, and deinit.
- H.264 skip-frame and keyframe tests should verify ack fields propagate correctly.
