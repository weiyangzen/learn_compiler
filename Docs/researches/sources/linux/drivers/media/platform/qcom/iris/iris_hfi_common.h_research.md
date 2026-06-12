# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_common.h

## Purpose
`iris_hfi_common.h` defines HFI abstractions shared by firmware generations: packet port/payload/flag enums, color metadata enums, command/response operation tables, subscription parameters, and common HFI helper prototypes.

## Important APIs/data structures
Important enums include `hfi_packet_port_type`, `hfi_packet_payload_info`, `hfi_packet_host_flags`, `hfi_color_primaries`, `hfi_transfer_characteristics`, and `hfi_matrix_coefficients`. `struct iris_hfi_command_ops` is the core virtual table for system and session commands. `struct iris_hfi_response_ops` exposes the response handler. `struct hfi_subscription_params` stores decoder source-change properties.

## Control flow
The header establishes how generic code calls generation-specific implementations: core/common code invokes `core->hfi_ops`, while IRQ handling invokes `core->hfi_response_ops`. It also defines payload and port encodings used when building and decoding HFI packets.

## Dependencies
It includes Linux types, V4L2 device definitions, and `iris_buffer.h`, with forward declarations for `iris_inst` and `iris_core`.

## Integration points
Both gen1 and gen2 command files populate `iris_hfi_command_ops`; response files populate `iris_hfi_response_ops`. Control setters call `session_set_property()` through this table, and stream helpers call session start/stop/pause/resume/drain operations through it.

## Risks
This is a cross-generation ABI boundary inside the driver. Adding operations requires every generation to either implement or safely leave them optional, and changing payload/port enum meanings affects gen2 packet construction and response validation.

## Test/build signals
Build all supported Iris firmware generations. Runtime coverage should include system init, session open/start/stop/close, property setting, buffer queue/release, DRC resume, drain resume, suspend/resume, and IRQ response dispatch.
