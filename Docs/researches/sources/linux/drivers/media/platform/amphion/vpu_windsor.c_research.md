# Research: sources/linux/drivers/media/platform/amphion/vpu_windsor.c

## Purpose
`vpu_windsor.c` implements the Amphion Windsor encoder firmware RPC backend. It lays out the shared host/firmware control area, translates common VPU commands and messages to Windsor firmware ids, configures stream and memory buffers, feeds YUV frames, and maps generic encode parameters into Windsor-specific encoder structures.

## Important APIs/Data Structures
- `struct windsor_iface` is the top-level firmware interface containing command/message descriptors, system config, firmware version, stream count, log buffer descriptor, and per-stream control-interface offsets.
- `struct windsor_ctrl_iface` stores firmware-visible offsets for each per-stream descriptor and parameter block.
- Per-stream structures include `vpu_enc_yuv_desc`, `vpu_enc_param`, `vpu_enc_expert_mode_param`, `vpu_enc_mem_pool`, `vpu_enc_encoding_status`, and `vpu_enc_dsa_status`.
- Exported backend functions include `vpu_windsor_init_rpc()`, `vpu_windsor_pack_cmd()`, `vpu_windsor_unpack_msg_data()`, `vpu_windsor_input_frame()`, `vpu_windsor_config_memory_resource()`, `vpu_windsor_config_stream_buffer()`, and `vpu_windsor_set_encode_params()`.
- Static command/message maps translate generic `VPU_CMD_ID_*` and `VPU_MSG_ID_*` ids to firmware ids.

## Control Flow
RPC initialization receives an allocated firmware buffer and boot address. `vpu_windsor_init_rpc()` computes firmware-relative offsets, places command and message rings, allocates per-stream control-interface blocks, and stores host virtual pointers in `shared->priv`. The common command layer calls `vpu_windsor_pack_cmd()` to convert command ids; frame encode commands carry a converted timestamp payload. Firmware events are translated by `vpu_windsor_convert_msg_id()` and optionally decoded by `vpu_windsor_unpack_msg_data()`.

For frame input, `vpu_windsor_input_frame()` fills the current stream's YUV descriptor from a vb2 buffer, including frame id, key-frame flag, luma address, and chroma address, then calls `vpu_session_encode_frame()`. Memory-resource configuration stores physical, firmware-virtual, and size fields into the pool selected by resource type. Stream-buffer configuration initializes descriptor pointers and configures the circular buffer in expert calibration fields. Parameter programming splits initial static setup from update setup: initial calls validate NV12/NV12M input, H.264 output, profile/level/size/GOP/bitrate fields, while updates program frame rate, QP, SAR, colorimetry, and CBR bitrate changes.

## Dependencies
The file depends on V4L2 codec controls and buffer APIs, videobuf2 DMA-contig, Amphion RPC definitions, command ids, VPU helpers, color conversion helpers, and i.MX8Q common system configuration. It is selected by the Amphion core operation table for Windsor-compatible encoder cores.

## Integration Points
- Implements hooks declared in `vpu_windsor.h` and consumed by `vpu_rpc.h` wrappers.
- Calls `vpu_imx8q_set_system_cfg_common()` for SoC-level system config.
- Calls `vpu_get_format()` and `vpu_get_vb_phy_addr()` from the V4L2 common layer when preparing input frames.
- Calls `vpu_session_encode_frame()` to submit encode work after descriptor preparation.
- Converts user-visible V4L2 H.264 profile, level, bitrate mode, SAR, and colorimetry fields into firmware values.

## Risks
- The checked source snapshot contains duplicated tokens, including a repeated `vpu_windsor_unpack_pic_info(pkt, data);` call for frame-done messages and an extra `{` at the start of `vpu_windsor_set_profile()`. The extra brace is a likely compile blocker.
- `vpu_windsor_input_frame()` ignores the return value from `vpu_windsor_fill_yuv_frame()` and proceeds to encode, so an invalid instance id can still reach session submission.
- Several setters ignore return values in `vpu_windsor_set_params()` after the format setter, including profile and level validation.
- Firmware pointer handling mixes physical addresses, boot-relative offsets, and values ORed with `0x80000000`; any mismatch in the firmware contract can corrupt stream buffer synchronization.
- `vpu_windsor_set_frame_rate()` stores numerator and denominator directly, while initial setup computes `denominator / numerator`; callers must understand both representations.

## Test/Build Signals
No build was run for this report. Compile should verify the snapshot syntax and structure definitions. Runtime signals should include RPC buffer `bytesused` fitting inside allocation, command/message id round trips, memory request handling, encode of single-plane and multi-plane NV12 input, stream-buffer pointer updates, H.264 profile/level rejection, dynamic bitrate update, SAR/color metadata propagation, and max stream count readback.
