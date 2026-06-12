# Research: sources/linux/include/linux/can/skb.h

## Purpose
Defines CAN-specific SKB allocation, echo, validation, ownership, and extension helpers for Classical CAN, CAN FD, CAN XL, and error frames.

## Important APIs/Data Structures
APIs include echo SKB put/get/free/flush, `alloc_can_skb()`, `alloc_canfd_skb()`, `alloc_canxl_skb()`, `alloc_can_err_skb()`, and `can_dropped_invalid_skb()`. Inline helpers manage CAN SKB extensions, socket ownership, echo clone creation, frame type checks, and payload length extraction.

## Control Flow
Transmit paths may clone an SKB for echo, store it by index, and later retrieve/free it. Validation helpers inspect SKB length and embedded frame length/flags to classify CAN, CAN FD, or CAN XL frames.

## Dependencies
Includes types, skbuff, CAN, net/can, and socket headers.

## Integration Points
Used by CAN drivers, PF_CAN core, CAN gateway extension tracking, and echo-loopback handling.

## Risks
Ownership helper only increments socket refcount if nonzero. `can_create_echo_skb()` consumes or frees the original SKB. CAN XL validation requires both length consistency and `CANXL_XLF`.

## Test/Build Signals
Tests should cover allocation sizes, echo lifecycle, invalid SKB drops, socket ownership after close, CAN XL length bounds, and RTR data length handling.
