# Research: sources/linux/drivers/media/platform/allegro-dvt/allegro-mail.h

## Purpose
This header defines the in-kernel representation of messages exchanged with the Allegro firmware mailbox. It separates high-level MCU message structures from the packed 32-bit word encoding implemented in `allegro-mail.c`.

## Important APIs/Data Structures
Important enums are `mcu_msg_type` and `mcu_msg_version`. Important structures include `mcu_msg_header`, `mcu_msg_init_request`, `create_channel_param`, `mcu_msg_create_channel`, `mcu_msg_create_channel_response`, `mcu_msg_put_stream_buffer`, `mcu_msg_encode_frame`, `mcu_msg_encode_frame_response`, and `union mcu_msg_response`. Public functions are `msg_type_name()`, `allegro_encode_config_blob()`, `allegro_decode_config_blob()`, `allegro_encode_mail()`, and `allegro_decode_mail()`.

## Control Flow
Callers fill a typed message structure with a header type/version and payload fields. The encoder converts it into firmware mailbox words. Responses are decoded into `union mcu_msg_response`, then dispatched by message type in `allegro-core.c`.

## Dependencies
The header depends on Linux integer types, `BIT()`, and kernel sizing conventions. It also encodes V4L2 codec values indirectly in `create_channel_param.codec` and mirrors firmware ABI versions `2018_2` and `2019_2`.

## Integration Points
`allegro-core.c` uses these structures to initialize firmware, create/destroy channels, push internal buffers, provide stream buffers, and request frame encoding. `allegro-mail.c` is the implementation owner for field packing and unpacking.

## Risks
This file represents a firmware ABI, so field order, widths, and version conditionals are high risk. `mcu_msg_encode_frame_response` contains fixed tile arrays whose bounds must match firmware-provided `num_column` and `num_row` handling in the core driver. Pointer-sized state is passed as `u64` handles, so callers must only use values that remain valid until response completion.

## Test/Build Signals
Build signals include successful compilation of both `allegro-mail.c` and `allegro-core.c` with no structure mismatch warnings. Runtime signals include successful `INIT`, `CREATE_CHANNEL`, and `ENCODE_FRAME` response decoding under both supported firmware versions.
