# Research: sources/linux/drivers/greybus/operation.c

## Purpose

This file implements Greybus operation and message handling. It allocates operation/message objects, sends requests and responses through host transports, receives incoming messages, matches responses, maps Greybus status codes to Linux errno values, handles timeouts/cancellation, and provides synchronous helper APIs.

## Important APIs/Data Structures

- `struct gb_operation` and `struct gb_message` objects are allocated from `gb_operation_cache` and `gb_message_cache`.
- `gb_operation_request_send()`, `gb_operation_request_send_sync_timeout()`, `gb_operation_sync_timeout()`, and `gb_operation_unidirectional_timeout()` are the main send APIs.
- `gb_connection_recv()` is the transport-facing receive entry point.
- `greybus_message_sent()` is the transport-facing send-completion entry point.
- `gb_operation_result_set()` enforces one-way result state transitions from `-EBADR` to `-EINPROGRESS` to a final result.
- `gb_operation_cancel()` and `gb_operation_cancel_incoming()` synchronously cancel operations during interruption or teardown.

## Control Flow

Outgoing operations are created with request and response messages, assigned an operation ID in `gb_operation_request_send()`, marked in progress, referenced, added to the connection active list, submitted to the host driver's `message_send()`, and optionally armed with a timer. Send completion does nothing for ordinary bidirectional requests unless the send failed; responses finish them later.

Incoming transport data reaches `gb_connection_recv()`, which validates header size and message length, then dispatches requests to `gb_connection_recv_request()` or responses to `gb_connection_recv_response()`. Incoming requests are copied into new operations and queued to the connection workqueue, where protocol handlers run and `gb_operation_response_send()` transmits responses. Incoming responses find the matching outgoing operation, validate payload length, copy response data, set the final result, and queue completion work.

Completion work deletes timers, optionally cancels stuck request messages after timeout, calls the requester callback, drops active state, and releases references.

## Dependencies

The file depends on Greybus connection state and host-driver callbacks, Linux workqueues, timers, wait queues, spinlocks, krefs, slab caches, and tracepoints. Transports must implement `message_send()` and `message_cancel()` and call back via `greybus_message_sent()` and `greybus_data_rcvd()`/`gb_connection_recv()` paths.

## Integration Points

Protocol code uses synchronous and unidirectional helpers for control/SVC requests. Connection teardown uses cancellation helpers. Transport drivers never interpret operation semantics; they only transmit buffers and report received data or send completion.

## Risks

Result state is intentionally sticky; late timeouts, responses, and cancellations race, and only the first final setter wins. Active-list reference handling must balance with workqueue completion or cancellation waiters can hang. Short response handling depends on operation flags. `gb_operation_request_send_sync_timeout()` returns `gb_operation_result()` even after interrupt-triggered cancellation, so callers see the final operation result rather than the wait error itself.

## Test/Build Signals

Build signals include cache/workqueue init from `gb_operation_init()` and exported operation symbols resolving. Runtime signals include request/response tracepoints, timeout behavior, unidirectional send completion, correct errno/status mapping, malformed response logs, and cancellation waits completing during connection disable.
