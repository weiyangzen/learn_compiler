# Research: sources/linux/include/linux/mailbox/arm_mhuv2_message.h

## Purpose
Defines the mailbox message payload structure for ARM MHUv2 data-transfer protocol clients.

## Important APIs/Data Structures
`struct arm_mhuv2_mbox_msg` contains `void *data` and `size_t len`, describing a message buffer and its length.

## Control Flow
There is no local control flow. Mailbox clients populate the structure and pass it to mailbox controller APIs; the controller interprets the data pointer and length.

## Dependencies
Includes `linux/types.h` for `size_t`.

## Integration Points
Used by ARM MHUv2 mailbox clients and controller code as the common message format.

## Risks
The structure does not own the data buffer; lifetime and DMA/accessibility constraints are the caller/controller contract. Length must match what the hardware channel supports.

## Test/Build Signals
Build coverage comes from MHUv2 mailbox drivers. Runtime tests should verify payload transfer for valid lengths and error handling for unsupported sizes.
