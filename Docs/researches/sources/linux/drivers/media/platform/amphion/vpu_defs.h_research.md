# Research: sources/linux/drivers/media/platform/amphion/vpu_defs.h

## Purpose

This header defines the common numeric protocol constants and firmware message payload structures used by Amphion command, message, encoder, decoder, and helper code.

## Important APIs/Data Structures

- `enum MSG_TYPE` names mailbox message types such as `INIT_DONE`, `PRC_BUF_OFFSET`, `BOOT_ADDRESS`, `COMMAND`, and `EVENT`.
- `VPU_IRQ_CODE_BOOT_DONE`, `VPU_IRQ_CODE_SNAPSHOT_DONE`, and `VPU_IRQ_CODE_SYNC` identify special firmware interrupt codes.
- `VPU_CMD_ID_*` values define generic driver command IDs for configure, start, stop, abort, reset, snapshot, firmware reset, update parameter, encode frame, decode/parse variants, frame-store allocation/release, timestamp, and debug.
- `VPU_MSG_ID_*` values define generic driver event IDs for start/stop/abort, memory requests, frame completion, sequence headers, resolution change, frame-store request/release, EOS, FIFO state, errors, firmware exceptions, skipped frames, and debug messages.
- Payload structs include `vpu_pkt_mem_req_data`, `vpu_enc_pic_info`, `vpu_dec_codec_info`, `vpu_dec_pic_info`, `vpu_fs_info`, and `vpu_ts_info`.
- Bitrate constants define encoder control ranges and defaults.

## Control Flow

- Front ends send `VPU_CMD_ID_*` through `vpu_cmds.c`; firmware adapters translate them to core-specific command IDs.
- Firmware adapters translate hardware event IDs back to `VPU_MSG_ID_*`, which `vpu_msgs.c` dispatches to generic handlers and codec callbacks.
- Message unpacking fills the payload structs in this header before invoking encoder/decoder callbacks.
- Decoder and encoder memory requests identify resource kinds through `VPU_ENC_MEMORY_RESOURSE` and `VPU_DEC_MEMORY_RESOURCE` values.
- Padding scode constants guide decoder drain/abort/buffer-flush data insertion.

## Dependencies

- Uses V4L2 definitions such as `struct v4l2_fract` and `VIDEO_MAX_PLANES`, so include order must provide media/V4L2 types.
- Consumed by most files in this subset: command code, message dispatch, codec front ends, helpers, debug, and Malone RPC.

## Integration Points

- `vpu_cmds.c` depends on command/message ID pairs for synchronous wait mapping.
- `vpu_msgs.c` dispatches based on `VPU_MSG_ID_*` values after firmware-specific conversion.
- `vdec.c` consumes `vpu_dec_codec_info`, `vpu_dec_pic_info`, `vpu_fs_info`, and scode IDs.
- `venc.c` consumes `vpu_enc_pic_info`, memory-resource IDs, and bitrate constants.
- `vpu_helpers.c` maps command/message IDs to debug names.

## Risks

- These generic IDs must stay synchronized with every firmware-specific adapter. A wrong conversion table causes callbacks to run for the wrong event.
- `VPU_ENC_MEMORY_RESOURSE` is misspelled in the enum name; external references must use the exact local spelling.
- Payload structs are shared interpretation contracts; firmware unpackers must initialize all fields that front ends rely on.
- Bitfield layout in `vpu_dec_codec_info` is C-compiler dependent but only used internally after unpacking, not as a raw wire struct.

## Test/Build Signals

- Build signal: command, message, helper, encoder, decoder, and Malone files compile against the same ID definitions.
- Runtime signal: debug flow names from `vpu_id_name()` should match observed firmware events.
- Behavioral signal: configure/start/stop/abort commands complete with expected message IDs and decoder/encoder callbacks receive correctly populated payload structs.
