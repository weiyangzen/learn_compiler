# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_msgs.h

## Purpose
`hfi_msgs.h` defines the host-side layout of messages emitted by Qualcomm Venus firmware through the HFI message queue. It is a protocol contract header: message identifiers, picture flags, and packed response/event structures are shared by message parsing code and the HFI transport.

## Important APIs/Data Structures
The file is entirely declarative. Message ID macros cover system responses (`HFI_MSG_SYS_INIT`, `HFI_MSG_SYS_PC_PREP`, `HFI_MSG_SYS_RELEASE_RESOURCE`, `HFI_MSG_SYS_PROPERTY_INFO`), events (`HFI_MSG_EVENT_NOTIFY`), session lifecycle replies (`HFI_MSG_SYS_SESSION_ABORT`, `HFI_MSG_SESSION_*`), and buffer completion replies (`HFI_MSG_SESSION_EMPTY_BUFFER`, `HFI_MSG_SESSION_FILL_BUFFER`). The packet structs all start with either `struct hfi_pkt_hdr` or `struct hfi_session_hdr_pkt`, preserving the common HFI framing before message-specific payload.

Key packet families are system completion packets, session completion packets, event notify packets, compressed fill-buffer-done packets, uncompressed multi-plane fill-buffer-done packets, property-info packets, and sequence-header packets. The `data[]` and `ext_event_data[]` flexible arrays model variable firmware payloads.

## Control Flow
There is no executable control flow. At runtime, HFI message dispatch code reads a generic packet header, switches on `pkt_type`, casts the raw message queue payload to one of these structs, and copies fields into Venus core or instance state. Buffer completion flow depends on `hfi_msg_session_empty_buffer_done_pkt` for input buffers and `hfi_msg_session_fbd_*` variants for output buffers.

## Dependencies
This header depends on HFI base packet structures defined before inclusion, especially `struct hfi_pkt_hdr` and `struct hfi_session_hdr_pkt`. It also assumes Linux integer typedefs such as `u32` and `u8` are available through included HFI headers. The message IDs mirror command IDs and property IDs used by the firmware protocol.

## Integration Points
`hfi_venus.c` consumes message types indirectly through `hfi_process_msg_packet()` and handles selected message returns such as `HFI_MSG_SYS_INIT`, `HFI_MSG_SYS_RELEASE_RESOURCE`, and `HFI_MSG_SYS_PC_PREP`. `hfi_parser.c` receives property payloads whose enclosing packets are represented here. Decoder code ultimately receives parsed buffer done and event notifications derived from these layouts.

## Risks
The structs represent a binary firmware ABI, so field order and width changes are high risk. Flexible array packets require callers to validate packet sizes before reading trailing payload. The plane-specific FBD structs require consumers to know when plane 1 and plane 2 payloads are present. Misinterpreting `flags`, `picture_type`, or buffer addresses can corrupt V4L2 buffer state or leak stale buffer ownership.

## Test/Build Signals
Successful compilation verifies that all message structs match references from HFI message parsing code. Runtime signals include successful system init completion, session init/end completion, buffer done callbacks, and event delivery for EOS, source change, and system error. Packet-size validation failures or `-EBADMSG` queue drops in the HFI transport are strong indicators that this ABI contract is out of sync.
