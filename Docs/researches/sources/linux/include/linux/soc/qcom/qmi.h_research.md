# Research: sources/linux/include/linux/soc/qcom/qmi.h

## Purpose
Defines generic Qualcomm QMI helpers: wire headers, TLV encoding descriptors, service lookup state, callback operations, transaction tracking, message handlers, and send/receive APIs over QRTR.

## Important APIs/Data Structures
`struct qmi_header` is the packed wire header. `enum qmi_elem_type`, `enum qmi_array_type`, and `struct qmi_elem_info` describe TLV encode/decode layouts. `struct qmi_service` tracks discovered service instances. `struct qmi_ops` supplies lookup/reset/message/client callbacks. `struct qmi_txn` tracks outstanding requests with IDR, mutex, completion, result, and decode target. `struct qmi_msg_handler` maps message type/ID to callbacks. `struct qmi_handle` owns socket, workqueue, buffers, lists, transactions, and handlers.

## Control Flow
A client initializes a handle, adds lookups or servers, initializes a transaction, sends a request, waits for completion, and cancels on timeout or teardown. Incoming QRTR data is decoded, matched to transactions or handlers, and delivered through callbacks.

## Dependencies
Depends on completions, IDR, lists, QRTR sockets/addresses, mutexes, workqueues, and endian/fixed-width types.

## Integration Points
Qualcomm service-registry, WLAN firmware, IPA, USB audio, and other QMI clients use these helpers to avoid open-coding QRTR/TLV handling.

## Risks
TLV descriptors must exactly match protocol structs. Transaction lifetime is synchronized with locks and completions, so cancel/response races matter. Receive buffer sizing must match service maximums.

## Test/Build Signals
Build signals are QMI clients compiling. Runtime signals include service lookup callbacks, request/response round trips, indication callbacks, timeout/cancel behavior, and decode errors for malformed messages.
