# Research: sources/linux/drivers/media/platform/amphion/vpu_malone.c

## Purpose

This file implements the Malone decoder firmware adapter for Amphion VPU cores. It lays out decoder RPC shared memory, configures firmware stream buffers and system tables, maps V4L2 formats to Malone formats, packs generic VPU commands into Malone command packets, converts Malone events back to generic message IDs, unpacks decoder event payloads, inserts codec-specific start-code/padding data, submits input bitstream data, and manages Malone per-instance command readiness.

## Important APIs/Data Structures

- `struct malone_iface` mirrors the firmware RPC/shared-memory interface, including command/message buffer descriptors, stream configuration, table descriptors, stream buffers, firmware version, debug buffer, system config, and per-stream state.
- `struct vpu_dec_ctrl` is driver-private per-core Malone state with pointers into codec/JPEG/seq/pic/gop/qmeter/dbglog tables and per-instance MCX stream-buffer registers.
- `enum vpu_malone_format` maps driver pixel formats to firmware codec format IDs.
- `fmt_mappings[]` maps V4L2 compressed formats to Malone formats and supports runtime disabling, for example RealVideo based on firmware version.
- `malone_cmds[]` and `malone_msgs[]` translate generic `VPU_CMD_ID_*`/`VPU_MSG_ID_*` values to/from Malone firmware command/event IDs.
- `padding_scodes[]` and `scode_handlers[]` define drain/abort/buffer-flush padding and codec-specific sequence/picture header insertion for VC1, VP8, and Spark.
- Public adapter functions are the `vpu_malone_*` symbols declared in `vpu_malone.h` and installed into decoder `vpu_iface_ops`.

## Control Flow

- `vpu_malone_init_rpc()` partitions the core RPC buffer into the Malone interface struct, command/message rings, parameter tables, sequence/picture/GOP/qmeter memory, debug log area, engine-access buffers, and encryption info. It stores firmware-relative addresses in `malone_iface` and virtual pointers in `vpu_dec_ctrl`.
- `vpu_malone_set_system_cfg()` fills common i.MX8Q system config and records per-instance MCX stream-buffer register addresses.
- `vpu_malone_config_stream_buffer()` writes the stream buffer physical start/rptr/wptr/end/lwm to MCX registers and tells firmware where the register block is.
- `vpu_malone_set_decode_params()` maps the V4L2 codec format, fills user-data and stream config, configures JPEG and display-immediate behavior, selects frame/non-frame input mode, and can update dynamic parameters.
- `vpu_malone_pack_cmd()` translates generic command IDs into Malone firmware IDs and packs command data for timestamps, frame-store allocation/release, and other commands.
- `vpu_malone_convert_msg_id()` maps firmware event IDs to generic VPU message IDs; `vpu_malone_unpack_msg_data()` decodes sequence headers, picture decoded, frame request/release, and frame ready messages into common structs.
- `vpu_malone_input_frame()` copies queued coded input into the circular stream buffer. Frame mode can insert sequence/picture headers before data and low-latency padding after data; non-frame mode copies payload directly. It then sends timestamp/size metadata with `vpu_session_fill_timestamp()`.
- `vpu_malone_pre_cmd()` waits for the per-instance API command ring to be less than half full, and `vpu_malone_post_cmd()` advances the firmware-visible API command write pointer after a command is sent.

## Dependencies

- Uses shared VPU structs and IDs from `vpu.h`, `vpu_defs.h`, `vpu_codec.h`, and `vpu_rpc.h`.
- Uses circular stream-buffer and mapping helpers from `vpu_helpers.c`.
- Uses i.MX8Q register/system config helpers from `vpu_imx8q.c` and register constants from `vpu_imx8q.h`.
- Uses V4L2/videobuf2 buffer APIs for input payload access and timestamps.
- Command/timestamp submission depends on `vpu_cmds.c`.

## Integration Points

- `vpu_rpc.c` installs these functions as decoder `vpu_iface_ops` for i.MX8Q platforms.
- `vdec.c` reaches Malone functions indirectly through `vpu_iface_*` calls for stream-buffer setup, decode parameters, scode insertion, input frame submission, and message unpacking.
- `vpu_msgs.c` depends on Malone event conversion/unpacking to route firmware messages to generic decoder callbacks.
- `vpu_core.c` uses `vpu_malone_get_data_size()` and `vpu_malone_init_rpc()` during core probe and interface initialization.

## Risks

- `malone_iface` is a firmware ABI structure. Field layout, buffer sizes, and firmware-relative address calculations must match firmware exactly.
- Stream-buffer register writes and circular-buffer copies mix physical addresses, firmware-relative addresses, and virtual pointers; confusing those domains can corrupt input or stall firmware.
- Command/message mapping tables must stay synchronized with `vpu_defs.h` and firmware IDs.
- Codec-specific header insertion is format-sensitive. Incorrect VC1/VP8/Spark scode generation can make otherwise valid bitstreams undecodable.
- Low-latency and display-immediate padding changes stream-buffer occupancy and depends on available space checked elsewhere.
- `vpu_malone_is_ready()` busy-waits with millisecond delays; firmware command-ring stalls directly delay command submission.

## Test/Build Signals

- Build signal: all declared `vpu_malone_*` functions link into decoder `vpu_iface_ops`.
- Probe signal: RPC bytes-used fits the reserved RPC region and firmware reports a version/max-stream count.
- Format signal: `vpu_malone_check_fmt()` accepts supported compressed and tiled NV12 formats and hides disabled RealVideo or fuse-disabled codecs.
- Decode signal: sequence-header, frame-request, picture-decoded, frame-ready, EOS, and stop events unpack into common structs and drive `vdec.c` callbacks.
- Stream signal: stream-buffer wptr/rptr debugfs values advance correctly after input and frame release/update operations.
