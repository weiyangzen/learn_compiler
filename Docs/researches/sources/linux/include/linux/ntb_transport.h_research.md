# Research: sources/linux/include/linux/ntb_transport.h

## Purpose
`ntb_transport.h` defines the higher-level NTB transport client API that presents queue pairs over an NTB link. It abstracts memory-window setup and doorbell signaling into enqueue/dequeue style data movement for NTB client drivers.

## Important APIs/Data Structures
- `struct ntb_transport_client` wraps a `device_driver` with probe/remove callbacks.
- `struct ntb_transport_qp` is the opaque queue-pair handle.
- `struct ntb_queue_handlers` contains receive, transmit, and event callbacks.
- Client registration APIs include `ntb_transport_register_client()`, `ntb_transport_unregister_client()`, `ntb_transport_register_client_dev()`, and `ntb_transport_unregister_client_dev()`.
- Queue APIs include `ntb_transport_create_queue()`, `ntb_transport_free_queue()`, `ntb_transport_rx_enqueue()`, `ntb_transport_tx_enqueue()`, `ntb_transport_rx_remove()`, link up/down/query, queue number, max size, and free TX entry count.

## Control Flow
A transport client registers with the NTB transport bus, probes a transport client device, creates one or more queue pairs, and supplies handler callbacks. It enqueues receive buffers before incoming data and transmit buffers for outgoing data. Completion and link events are reported asynchronously through the configured handlers.

## Dependencies
The header uses the driver model's `struct device` and `struct device_driver`, plus the opaque NTB transport implementation. It builds on the lower-level `ntb.h` framework even though that dependency is abstracted away here.

## Integration Points
Kernel NTB consumers use this API when they need message or stream transport rather than direct doorbell and memory-window management. The queue-pair abstraction is the integration boundary between NTB hardware-specific transport setup and client protocol logic.

## Risks
Clients must keep callback data alive until queued buffers complete or are removed. Link state can change asynchronously, so TX/RX paths must handle event callbacks and query failures. Queue maximum size and free-entry counts must be respected to avoid failed enqueues or data truncation.

## Test/Build Signals
Tests should register a client, create/free queues, cycle link up/down, enqueue TX/RX buffers at boundary sizes, and verify callbacks fire with correct lengths and user data. Multi-queue tests should confirm stable queue numbers and independent flow control.
