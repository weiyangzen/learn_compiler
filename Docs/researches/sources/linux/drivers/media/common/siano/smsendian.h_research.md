# Research: sources/linux/drivers/media/common/siano/smsendian.h

## Purpose
`smsendian.h` declares the Siano message endian-normalization helpers used at protocol boundaries. It hides whether a build needs actual conversions and gives callers a stable API for transmit messages, receive messages, and message headers.

## Important APIs/Data Structures
The header declares `smsendian_handle_tx_message(void *buffer)`, `smsendian_handle_rx_message(void *buffer)`, and `smsendian_handle_message_header(void *msg)`. It includes `asm/byteorder.h` so callers and the implementation share the architecture endian definitions.

## Control Flow
The header has no control flow. Its API implies callers should normalize headers before inspecting routing fields and normalize payloads before higher-level code interprets protocol-specific structs.

## Dependencies
It depends only on architecture byte-order definitions. The implementation depends on `smscoreapi.h`, but this header avoids pulling in the larger protocol contract for consumers that only need prototypes.

## Integration Points
The declarations are used by Siano core or bus transport code that exchanges firmware protocol messages. Correct use is a prerequisite for `smscore_onresponse()` routing and for request construction on big-endian hosts.

## Risks
The functions accept `void *`, so type safety and message-size validation are left to callers. If new callers skip the header conversion step on big-endian systems, later payload conversion and message dispatch can operate on incorrect lengths/types.

## Test/Build Signals
Build signals include successful linkage against `smsendian.c` exports. Runtime signals are mostly visible on big-endian platforms: correct response ids, valid lengths, and unchanged raw media payload bytes.
