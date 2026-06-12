# Research: sources/linux/drivers/media/platform/amphion/vpu_malone.h

## Purpose

This header declares the Malone decoder firmware adapter interface used by the generic Amphion RPC layer. It exposes initialization, shared-memory setup, stream-buffer control, decode parameter programming, command/message conversion, input submission, command readiness, and format support functions.

## Important APIs/Data Structures

- RPC/core setup declarations: `vpu_malone_get_data_size()`, `vpu_malone_init_rpc()`, `vpu_malone_set_log_buf()`, `vpu_malone_set_system_cfg()`, `vpu_malone_get_version()`, and `vpu_malone_get_max_instance_count()`.
- Stream-buffer declarations: `vpu_malone_get_stream_buffer_size()`, `vpu_malone_config_stream_buffer()`, `vpu_malone_get_stream_buffer_desc()`, and `vpu_malone_update_stream_buffer()`.
- Decode/session declarations: `vpu_malone_set_decode_params()`, `vpu_malone_add_scode()`, `vpu_malone_input_frame()`, and `vpu_malone_init_instance()`.
- Protocol declarations: `vpu_malone_pack_cmd()`, `vpu_malone_convert_msg_id()`, and `vpu_malone_unpack_msg_data()`.
- Capability declarations: `vpu_malone_check_fmt()` and `vpu_malone_enable_format()`.
- Command-ring readiness declarations: `vpu_malone_is_ready()`, `vpu_malone_pre_cmd()`, and `vpu_malone_post_cmd()`.

## Control Flow

- Core probe allocates adapter-private data using `vpu_malone_get_data_size()` and initializes shared memory with `vpu_malone_init_rpc()`.
- Core configuration sets firmware log and system config before firmware starts processing commands.
- Decoder start paths configure stream buffers and decode parameters, then generic command code calls Malone pack/pre/post hooks.
- Message dispatch converts and unpacks Malone events through the declared conversion helpers.
- Decoder input paths submit bitstream payloads through `vpu_malone_input_frame()` and may inject padding through `vpu_malone_add_scode()`.

## Dependencies

- Requires shared declarations for `struct vpu_shared_addr`, `struct vpu_buffer`, `struct vpu_rpc_buffer_desc`, `struct vpu_rpc_event`, `struct vpu_decode_params`, `struct vpu_inst`, and `enum vpu_core_type` from surrounding headers.
- Implemented by `vpu_malone.c` and selected by `vpu_rpc.c` for i.MX8Q decoder cores.

## Integration Points

- `vpu_rpc.c` installs these functions into decoder `vpu_iface_ops`.
- `vdec.c` indirectly uses these declarations through `vpu_iface_*` wrappers.
- `vpu_core.c` uses setup/version/max-instance functions during firmware core initialization.
- `vpu_msgs.c` relies on conversion and unpack helpers via generic interface wrappers.

## Risks

- This header is the contract between generic RPC code and the Malone implementation; signature drift breaks the decoder interface table.
- Callers must respect instance indices and stream-buffer ownership, because the adapter accesses per-instance firmware registers.
- Format enabling/disabling is global to the adapter mapping table, so runtime version-based changes affect later capability enumeration.

## Test/Build Signals

- Build signal: decoder `vpu_iface_ops` initializes cleanly with every declared function used in `vpu_rpc.c`.
- Runtime signal: decoder core probe, stream-buffer setup, decode parameter programming, input submission, and message unpacking all route through these adapter functions.
- Capability signal: format enumeration changes after `vpu_malone_get_version()` updates disabled formats.
