# Research: sources/linux/include/linux/omap-mailbox.h

## Purpose
Defines the basic OMAP mailbox message type and conversion helper for interprocessor communication.

## Important APIs/data structures
`mbox_msg_t` is a `uintptr_t`, and `omap_mbox_message(data)` converts data to the 32-bit mailbox payload representation.

## Control flow
Mailbox users cast pointer/integer-like data into the common message type and then into the 32-bit hardware message field for send/receive paths implemented elsewhere.

## Dependencies
Depends on standard integer pointer width definitions and OMAP mailbox hardware using 32-bit messages.

## Integration points
Integrates OMAP interprocessor communication clients with the mailbox controller's payload type.

## Risks
Pointer truncation is possible on wider address spaces if callers treat arbitrary pointers as mailbox payloads. Payload interpretation must be agreed by both endpoints.

## Test/build signals
Build signals are mailbox clients compiling with the typedef. Runtime signals are endpoint messages matching the expected 32-bit protocol values.
