# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_gen1_defines.h

## Purpose
`iris_hfi_gen1_defines.h` is the gen1 HFI protocol contract. It defines command/message/event/property IDs, buffer flags and types, codec/session constants, rate-control constants, and all fixed packet/payload structs used by gen1 command and response code.

## Important APIs/data structures
Important constants include `HFI_CMD_*`, `HFI_MSG_*`, `HFI_EVENT_*`, `HFI_PROPERTY_*`, `HFI_BUFFER_*`, `HFI_VIDEO_CODEC_*`, `HFI_SESSION_TYPE_*`, and picture/rate-control flags. Key structs include packet headers, session open/command/property/buffer packets, firmware event and init/property responses, decoder source-change payloads, buffer requirement/count/size structs, encoder bitrate/QP/rate-control structs, and empty/fill/release buffer done messages.

## Control flow
The header is declarative. Command code fills these structs and writes them to the command queue; response code casts firmware messages back to these exact layouts and dispatches by `pkt_type`.

## Dependencies
It includes Linux types and is consumed by gen1 command/response code and some control setters that need gen1-specific constants and payload structs.

## Integration points
Control translation uses rate-control, entropy, profile/level, and QP structs. Buffer handling uses empty/fill/release packet formats. Source-change handling parses `hfi_event_data` and related property payloads to update V4L2 format state.

## Risks
This header mirrors firmware ABI. Field ordering, sizes, IDs, and sentinel constants must not change unless firmware changes with it. Several structs include flexible arrays, so packet-size calculations in command/response code must remain consistent.

## Test/build signals
Build catches missing IDs/structs. Runtime signals are firmware accepting generated packets, response size validation passing, correct DRC metadata parsing, and correct buffer completion for ETB/FTB messages.
