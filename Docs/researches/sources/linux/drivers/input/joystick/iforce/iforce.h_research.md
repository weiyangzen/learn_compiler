# Research: sources/linux/drivers/input/joystick/iforce/iforce.h

## Purpose
This header defines the shared data model, constants, command IDs, transport interface, and exported function prototypes for the I-Force USB/RS232 joystick and wheel driver family.

## Important APIs/data structures
Key structures are `struct iforce_core_effect`, `struct iforce_device`, `struct iforce_xport_ops`, and `struct iforce`. Constants define maximum packet length, maximum effects, core/modifier state bits, command IDs, transmit buffer size, and transmit flags. Helper macros `HI`, `LO`, `HIFIX80`, `TIME_SCALE`, and `XMIT_INC` support packet encoding and circular-buffer movement.

## Control flow
The header itself has no runtime flow, but it establishes the contract: transports fill `iforce->xport_ops`, common initialization calls `get_id` and later open/close call `start_io`/`stop_io`, packet senders enqueue commands with `iforce_send_packet()`, and transports invoke `iforce_process_packet()` on received data.

## Dependencies
It includes kernel input, module, spinlock, circular buffer, mutex, and ioport/resource headers. It depends on the input FF subsystem definitions used by implementation files.

## Integration points
All iforce implementation files include this header. The function prototypes are the link points among common initialization, FF upload logic, packet processing, and USB/serio transports. The extern driver declarations document optional transport modules.

## Risks
`XMIT_INC` mutates its argument without a do-while wrapper, so it must be used carefully as a statement macro. `HIFIX80` intentionally avoids one encoded value but performs signed arithmetic that needs caller expectations. The shared `struct iforce` is transport-embedded, so lifetime is controlled by transport disconnect paths.

## Test/build signals
Build signals are clean compilation of all common and transport sources against this header. ABI-style checks include keeping command IDs synchronized with packet builders, ensuring exported prototypes match definitions, and verifying `XMIT_SIZE` remains a power of two for mask-based wraparound.
