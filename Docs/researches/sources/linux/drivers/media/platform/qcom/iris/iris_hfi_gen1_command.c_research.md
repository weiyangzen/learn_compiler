# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_gen1_command.c

## Purpose
`iris_hfi_gen1_command.c` implements the gen1 firmware command backend for `struct iris_hfi_command_ops`. It builds fixed-layout HFI C structs for system commands, session lifecycle, property programming, buffer queue/release, drain, and generation-specific instance allocation.

## Important APIs/data structures
The file exports `iris_hfi_gen1_command_ops_init()` and `iris_hfi_gen1_get_instance()`. Internally it uses gen1 packet structs from `iris_hfi_gen1_defines.h`, `struct iris_buffer`, `struct iris_inst`, `struct iris_hfi_prop_type_handle`, and queue APIs. The op table provides `sys_init`, `sys_image_version`, `sys_interframe_powercollapse`, `sys_pc_prep`, `session_open`, `session_set_config_params`, `session_set_property`, `session_start`, `session_queue_buf`, `session_release_buf`, `session_resume_drc`, `session_stop`, `session_drain`, and `session_close`.

## Control flow
System init sends OX architecture, image-version get-property, codec power-plane enable, and power-collapse prep packets. Session open maps V4L2 codec/domain into gen1 session domain/codec and waits for response. Session start on the output plane loads resources, starts the session, and marks `IRIS_INST_SUB_LOAD_RESOURCES`. Stop handles decoder flush/release or encoder stop/release sequences and completes outstanding vb2 buffers with error on teardown. Buffer queueing dispatches input, output/DPB, and internal buffers to the corresponding fixed gen1 packet. Property programming builds `HFI_CMD_SESSION_SET_PROPERTY` packets through a type switch, and config setup walks platform default property lists through handler tables.

## Dependencies
It depends on `iris_hfi_gen1.h`, `iris_hfi_gen1_defines.h`, `iris_instance.h`, `iris_vpu_buffer.h`, HFI queue APIs, state wait/change helpers, V4L2 pixel formats, and buffer helpers.

## Integration points
Generic stream/control/buffer code calls this file through `core->hfi_ops` on gen1 platforms. Platform config arrays decide which property handlers run for decoder input/output and encoder input. Gen1 response handling completes waits started by open/start/stop/release paths.

## Risks
The packet builder has per-property struct packing rules; wrong payload size or buffer type breaks firmware parsing. Some paths wait synchronously for firmware responses, so missing completions can hang until timeout. Drain uses a sentinel `0xdeadb000` EOS buffer address that response handling must recognize.

## Test/build signals
Signals include sys init response, session open/start/stop/close, decoder flush on streamoff, internal buffer set/release, frame-rate and format property acceptance, DRC continue, drain EOS handling, and no `iris_wait_for_session_response()` timeouts.
