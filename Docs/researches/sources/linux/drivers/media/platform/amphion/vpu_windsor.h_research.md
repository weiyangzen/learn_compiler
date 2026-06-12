# Research: sources/linux/drivers/media/platform/amphion/vpu_windsor.h

## Purpose
`vpu_windsor.h` exposes the Windsor encoder firmware backend entry points to the Amphion common RPC and core code. It declares functions for shared-memory layout, command/message translation, stream and memory resource configuration, encode parameter programming, frame input, and firmware capability queries.

## Important APIs/Data Structures
- RPC setup: `vpu_windsor_get_data_size()`, `vpu_windsor_init_rpc()`, `vpu_windsor_set_log_buf()`, and `vpu_windsor_set_system_cfg()`.
- Command/message helpers: `vpu_windsor_pack_cmd()`, `vpu_windsor_convert_msg_id()`, and `vpu_windsor_unpack_msg_data()`.
- Stream and memory helpers: `vpu_windsor_config_memory_resource()`, `vpu_windsor_config_stream_buffer()`, `vpu_windsor_update_stream_buffer()`, and `vpu_windsor_get_stream_buffer_desc()`.
- Encoder operations: `vpu_windsor_set_encode_params()` and `vpu_windsor_input_frame()`.
- Firmware queries: `vpu_windsor_get_version()` and `vpu_windsor_get_max_instance_count()`.

## Control Flow
The Amphion core wires these declarations into a `struct vpu_iface_ops` implementation. Common code allocates backend-private storage using `vpu_windsor_get_data_size()`, initializes shared memory through `vpu_windsor_init_rpc()`, configures buffers and parameters as an instance is created, and calls frame/input and command helpers during streaming.

## Dependencies
The header relies on Amphion types from surrounding includes: `struct vpu_shared_addr`, `struct vpu_buffer`, `struct vpu_rpc_event`, `struct vpu_rpc_buffer_desc`, `struct vpu_encode_params`, and `struct vpu_inst`. It also uses `dma_addr_t`, `u32`, `bool`, and `struct vb2_buffer` from kernel/V4L2 headers.

## Integration Points
- Included by the Windsor implementation and by operation-table construction code that assigns Windsor hooks.
- Mirrors the generic backend contract in `vpu_rpc.h`.
- Connects encoder V4L2 state with firmware-specific shared-memory fields.

## Risks
- As a pure declaration header, correctness depends on exact signature alignment with both `vpu_windsor.c` and `struct vpu_iface_ops`.
- The header does not document ownership of `shared->priv` or buffer lifetime; callers must follow the backend allocation sequence.
- Invalid instance handling is delegated to implementation; not all declared calls guarantee bounds checks.

## Test/Build Signals
No build was run for this report. A normal Amphion compile should catch prototype drift. Runtime signals should focus on backend selection, RPC initialization, per-stream buffer setup, and H.264 encode parameter acceptance/rejection.
