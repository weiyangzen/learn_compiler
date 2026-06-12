# Research: sources/linux/include/linux/greybus/operation.h

## Purpose
This header defines Greybus operations, the request/response RPC objects sent over Greybus connections.

## Important APIs/Data Structures
`struct gb_message` wraps an operation message header, payload pointer/size, backing buffer, and host-controller private pointer. `struct gb_operation` tracks connection, request/response messages, flags, type, id, errno result, work, callback, completion, timer, kref, waiter count, active flag, connection list link, and private data. Enums and macros define operation results, message size bounds, response bit, timeout, and operation flags.

## Control Flow
Code creates operations with `gb_operation_create*()`, fills payloads, sends asynchronously or synchronously, handles completions/timeouts, and releases references. Incoming data is dispatched through `gb_connection_recv()`. Host drivers report send completion through `greybus_message_sent()`.

## Dependencies
The header depends on completions, krefs, timers, workqueues, Greybus connection, host device, and common operation message headers from the protocol definitions.

## Integration Points
All Greybus protocol drivers use the sync or unidirectional wrappers to exchange messages. Host-controller drivers use `gb_message` and callbacks for transport-level send/cancel handling.

## Risks
Payload sizes must respect `GB_OPERATION_MESSAGE_SIZE_MAX` and connection limits. Timeout, cancellation, and incoming operation paths are reference-counted and concurrent. Short-response and unidirectional flags change validation behavior.

## Test/Build Signals
Build signals include operation core init/exit. Runtime signals include synchronous request completion, timeout cancellation, incoming handler dispatch, message send status propagation, and no leaked operations on disconnect.
