# Research: sources/linux/drivers/input/joystick/iforce/iforce-packets.c

## Purpose
This file provides common packet transmit buffering and inbound packet decoding for I-Force devices. It converts incoming joystick/wheel/status packets to input events and queues outgoing command packets for the active transport.

## Important APIs/data structures
Exports are `iforce_send_packet()`, `iforce_control_playback()`, `iforce_process_packet()`, and `iforce_dump_packet()`. The transmit path uses `iforce->xmit` circular buffer, `xmit_lock`, and transport `xmit()` callback. The receive path uses hat lookup data and `iforce->core_effects` flags.

## Control flow
`iforce_send_packet()` writes command ID, length, and payload into the circular buffer under spinlock and triggers transport transmission when the buffer was empty. `iforce_process_packet()` handles joystick packet `0x01`, wheel packet `0x03`, and status packet `0x02`. Status packets update deadman button state, FF_STATUS events, and clear update flags for modifier addresses.

## Dependencies
The file depends on circular-buffer macros, spinlocks, input reporting APIs, unaligned little-endian helpers, and transport callbacks declared in `iforce.h`.

## Integration points
`iforce-ff.c` and `iforce-main.c` use the send/control APIs. `iforce-usb.c` and `iforce-serio.c` call `iforce_process_packet()` after receiving transport-specific frames. Input FF status events are emitted back to userspace through the input core.

## Risks
Transmit buffer overflow returns `-1` rather than a specific errno. `mark_core_as_ready()` matches modifier addresses, so malformed status packets can warn about unused effects and leave update flags set. Packet handlers assume minimum lengths for indexed data fields beyond the packet ID.

## Test/build signals
Build with the common iforce object. Runtime tests should cover circular-buffer wraparound, insufficient-space warnings, joystick and wheel packet decoding, FF start/stop status reporting, and status packets clearing `FF_CORE_UPDATE`.
