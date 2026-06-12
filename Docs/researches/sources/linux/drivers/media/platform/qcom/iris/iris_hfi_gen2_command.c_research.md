# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_gen2_command.c

## Purpose
`iris_hfi_gen2_command.c` implements the gen2 HFI command backend. It builds gen2 header-plus-packet messages for system commands, session lifecycle, property configuration, subscription modes, start/stop/pause/resume/drain, buffer queue/release, and gen2 instance allocation.

## Important APIs/data structures
Exports are `iris_hfi_gen2_command_ops_init()` and `iris_hfi_gen2_get_instance()`. Internals use `struct iris_inst_hfi_gen2`, `struct iris_hfi_header`, `struct iris_hfi_packet`, `struct iris_hfi_buffer`, `struct hfi_subscription_params`, `struct iris_hfi_prop_type_handle`, and `iris_hfi_command_ops`. Constants size the system init, IFPC, and no-payload packets.

## Control flow
System commands allocate temporary packet buffers, fill them with helper builders, write them locked to the command queue, and free them. Session open allocates the reusable 4K packet, sends `HFI_CMD_OPEN`, sets codec, and for decoders disables default headers. Configuration maps V4L2 planes to HFI ports, walks platform config arrays by codec/domain/plane, and sends properties for resolution, crop, bit depth, coded frames, min output count, colorspace, profile/level/tier, OPB, color format, stride/scanline, frame rate, and AV1 features. Decoder start programs port-settings-change and property subscriptions before `HFI_CMD_START`. Buffer commands translate driver buffer types to HFI buffer types/ports and send `HFI_CMD_BUFFER`; release sets the host release flag.

## Dependencies
It depends on bitfield helpers, `iris_hfi_gen2.h`, `iris_hfi_gen2_packet.h`, platform config arrays, V4L2 formats, buffer state, and HFI queue APIs.

## Integration points
Generic stream/control/buffer code uses this file through `core->hfi_ops`. `iris_hfi_gen2_packet.c` provides packet builders. Response code consumes subscription snapshots and buffer commands emitted here.

## Risks
The reusable packet is fixed at 4096 bytes and assumes built messages fit. Port mapping differs by encoder/decoder and by buffer type; mistakes route buffers/properties to the wrong firmware port. Subscription setup uses local `payload[32]` arrays, so platform config lists must fit that bound. COMV buffer count is updated specially for AV1.

## Test/build signals
Signals include system init, session open/codec/default-header programming, property acceptance for all supported codecs, input/output port subscriptions, start/stop/pause/resume/drain, buffer queue and release, AV1 COMV count, and no packet-size/queue-write failures.
