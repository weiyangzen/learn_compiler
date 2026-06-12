# Research: sources/linux/include/linux/greybus/greybus_protocols.h

## Purpose
This header is the central Greybus wire-protocol contract. It defines packed operation headers, request type values, status codes, and request/response payload structures for core and function protocols.

## Important APIs/Data Structures
`struct gb_operation_msg_hdr` is common to all operation messages. The file defines payloads for control, APBridge, firmware download/management, authentication, bootrom, power supply, HID, I2C, GPIO, PWM, SPI, SVC, raw, UART, loopback, SDIO, camera, lights, audio, and log protocols. All numeric wire fields use fixed-size little-endian types and many structures use flexible arrays.

## Control Flow
Protocol drivers create Greybus operations with a type constant, fill the matching request payload, send through a connection, and parse the response payload and common result byte. Some payloads represent unsolicited unidirectional events from a module to the AP.

## Dependencies
The header depends on Linux fixed-width types and bit macros. It is included by operation, control, SVC, and protocol driver implementations.

## Integration Points
Every Greybus transport and function driver relies on these definitions for ABI-compatible encoding. The structures bridge Linux subsystems such as GPIO, SPI, HID, power supply, SDIO, camera, lights, ALSA-style audio, UART, and firmware loading to Greybus messages.

## Risks
This is an ABI: reordering enum values, changing packed layouts, or changing flexible-array semantics breaks remote firmware/modules. Parsers must validate sizes before reading variable-length fields. Several values intentionally mirror Linux subsystem constants and must remain synchronized.

## Test/Build Signals
Build signals include all Greybus protocol drivers compiling against the same definitions. Runtime signals include successful version negotiation, operation result handling, round-trip payload size validation, and interoperability with modules implementing the documented protocol IDs.
