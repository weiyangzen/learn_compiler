# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/venc_ipi_msg.h

## Purpose

This header defines the encoder IPI message ABI between the application processor and MediaTek VPU/SCP firmware. It provides message IDs and payload structures for encoder init, parameter setting, encode, and deinit commands and acknowledgements.

## Important APIs/Data Structures

- `enum venc_ipi_msg_id` defines AP command IDs based at `0xC000` and VPU acknowledgement IDs based at `0xD000`.
- `struct venc_ap_ipi_msg_init` sends the AP encoder instance pointer to firmware.
- `struct venc_ap_ipi_msg_set_param` and `_ext` carry parameter id and parameter arrays.
- `struct venc_ap_ipi_msg_enc`, `_ext`, and `_ext_34` carry encode mode, input buffer addresses, output bitstream address/size, and optional extended frame data.
- `struct venc_ap_ipi_msg_deinit` tears down the firmware instance.
- `struct venc_vpu_ipi_msg_common` is the common ack header.
- `struct venc_vpu_ipi_msg_init`, `_set_param`, `_enc`, and `_deinit` carry operation-specific acknowledgement data.
- `enum venc_ipi_msg_enc_state` describes frame, partial, skip, and error encode states.

## Control Flow

- AP sends init and receives a firmware instance address plus optional ABI version.
- AP sends set-param messages before or during streaming; firmware acks completion.
- AP sends encode messages for headers or frames; firmware returns encode state, keyframe flag, and bitstream size.
- AP sends deinit when the stream/backend is released.

## Dependencies

- Message values and structure layouts must match firmware.
- Parameter ids are `enum venc_set_param_type` values from the encoder backend API.
- 34-bit IOVA support depends on SoC pdata selecting `_ext_34` encode messages.

## Integration Points

- Constructed and parsed by `venc_vpu_if.c`.
- H.264 and VP8 backends call `vpu_enc_*()` wrappers rather than using these structs directly.
- Extended messages support newer SCP firmware and extra H.264 frame/crop metadata.

## Risks

- ABI layout is sensitive to 32-bit firmware versus 64-bit kernel pointer sizes; reserved fields are present to preserve layout.
- The basic encode message stores DMA addresses in 32-bit fields, so 34-bit platforms must use the dedicated 64-bit-address structure.
- Fixed-size data arrays require callers to keep item counts and payloads aligned with firmware expectations.
- Unsupported or mismatched ABI versions are detected in the wrapper but cannot be fixed at this layer.

## Test/Build Signals

- Build validates wrapper code against all message structures.
- Runtime init should return a valid `vpu_inst_addr` and acceptable ABI version.
- Encode tests on both legacy and extended/34-bit platforms should verify firmware receives correct addresses, frame info, and output sizes.
