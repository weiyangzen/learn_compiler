# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_gen2_defines.h

## Purpose
`iris_hfi_gen2_defines.h` defines the second-generation HFI protocol IDs, enums, flags, and debug header used by gen2 packet construction and response parsing.

## Important APIs/data structures
It defines command ranges and IDs (`HFI_CMD_*`), property ranges and IDs (`HFI_PROP_*`), session/system error ranges, information ranges, rate-control modes, sequence-header modes, rotation/flip enums, color formats, codec types, picture flags, buffer types, host/firmware buffer flags, firmware packet flags, and `struct hfi_debug_header`.

## Control flow
The header is declarative. Command code emits these IDs and enum values in `iris_hfi_packet` payloads; response code classifies packet types by begin/end ranges and translates buffer, picture, info, error, and debug values back to driver state.

## Dependencies
It includes Linux types and is included by gen2 packet, command, response, and some control code.

## Integration points
Control setters use gen2 property IDs and rate/header/rotation/flip constants. Packet validation and dispatch use the begin/end ranges. Buffer queue/release and completion use the buffer type and flag enums.

## Risks
This is firmware ABI. Range comparisons in response code use strict begin/end checks, so new IDs must remain inside the defined ranges. Changing flags or enum values breaks packet interpretation across command and response paths.

## Test/build signals
Runtime signals include firmware accepting gen2 packets, response dispatch into the intended handlers, correct V4L2 frame flags from picture flags, correct EOS/PSC last handling, and debug queue parsing.
