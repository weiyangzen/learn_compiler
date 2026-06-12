# Research: sources/linux/drivers/gpu/drm/amd/display/include/hdcp_msg_types.h

## Purpose
Defines HDCP wire-message identifiers and the generic message container used by HDCP DDC/AUX transaction code.

## Important APIs/data structures
`enum hdcp_message_id` covers HDCP 1.4 reads/writes, HDCP 2.2 AKE/LC/SKE/repeater messages, RX status, content stream type, and PS175-specific command/response IDs. `enum hdcp_version`, `enum hdcp_link`, and `enum hdcp_message_status` classify each transaction. `struct hdcp_protection_message` carries version, DVI link, message ID, length, retry count, data pointer, and completion status.

## Control flow
No executable logic is present. Message producers fill the container, transport code interprets `msg_id` and `version`, and status is written back after retries.

## Dependencies
Requires fixed-width integer types. It is otherwise self-contained.

## Integration points
Used by HDCP DDC/AUX helpers and authentication state machines to issue reads/writes without hard-coding transport details in each state.

## Risks
Message length and buffer ownership are external to this structure. A wrong `version`/`msg_id` pairing can target the wrong register or AUX transaction. PS175 IDs are vendor-specific and should not be treated as standard HDCP messages.

## Test/build signals
Compile signals come from HDCP transport switch coverage over message IDs. Runtime signals include successful BKSV/R0/KSV FIFO reads for HDCP 1.4 and AKE/LC/SKE/repeater message sequencing for HDCP 2.2.
