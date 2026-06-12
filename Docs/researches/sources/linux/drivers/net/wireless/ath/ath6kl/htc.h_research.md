# Research: sources/linux/drivers/net/wireless/ath/ath6kl/htc.h

## Purpose

`htc.h` defines the Host Target Communications protocol contract used by ath6kl. It contains HTC frame formats, control message IDs, service IDs, endpoint IDs, packet containers, endpoint callbacks, credit distribution structures, endpoint/target state, operation tables, and helpers shared by mailbox and pipe HTC implementations.

## Important APIs and Data Structures

Protocol structures include `struct htc_frame_hdr`, `struct htc_ready_msg`, `struct htc_ready_ext_msg`, `struct htc_conn_service_msg`, `struct htc_conn_service_resp`, setup-complete messages, trailer record headers, credit reports, lookahead reports, and bundle lookahead reports. Service IDs define WMI control and WMI data AC services. `enum htc_endpoint_id` defines endpoint slots from `ENDPOINT_0` through `ENDPOINT_MAX`.

Runtime structures include `struct htc_packet` for TX/RX packet state, `struct htc_ep_callbacks` for upper-layer callbacks, service connect request/response structs, `struct htc_endpoint_credit_dist` for credit accounting, `struct ath6kl_htc_credit_info`, `struct htc_endpoint_stats`, `struct htc_endpoint`, `struct htc_control_buffer`, `struct htc_pipe_txcredit_alloc`, `struct ath6kl_htc_ops`, and `struct htc_target`.

Helper APIs are `ath6kl_htc_rxmsg_pending_handler()`, `set_htc_pkt_info()`, `htc_rxpkt_reset()`, `set_htc_rxpkt_info()`, `get_queue_depth()`, `ath6kl_htc_pipe_attach()`, and `ath6kl_htc_mbox_attach()`.

## Control Flow

HTC startup waits for a target ready message, records target credits and credit size, connects services, sends setup complete, then moves data through endpoint-specific queues. TX wraps payloads in `htc_frame_hdr`, consumes credits when credit flow is enabled, submits through HIF, and completes through endpoint callbacks. RX validates lookahead/header fields, fetches payloads, parses trailers for credit and lookahead records, and calls endpoint RX callbacks. The operation table lets mailbox and pipe transports implement those phases differently.

## Dependencies

The header includes `common.h` and relies on Linux list, spinlock, skbuff, and endian types through common/kernel includes. It is shared with `core.h`, `hif.h`, `hif-ops.h`, `htc_mbox.c`, `htc_pipe.c`, and debug code.

## Integration Points

WMI services are mapped to HTC service IDs and endpoints. HIF transports consume `struct htc_packet` and `struct htc_target`. Core stores the active HTC ops and target pointer in `struct ath6kl`. Debugfs reads endpoint statistics and credit distribution fields defined here. Pipe HTC uses the pipe substructure in each endpoint; mailbox HTC uses credit distribution and bundling fields in the common target.

## Risks

The frame header layout is protocol-sensitive and explicitly warns against field reordering because hardware lookahead depends on the first four bytes. Queue depth calculation is O(n), which is acceptable for small queues but can become costly in hot paths if queue depths grow. Several credit, endpoint, and callback fields are mutable across interrupt/completion contexts, so the associated locks in `struct htc_target` are part of the data contract. Flexible protocol version handling must preserve compatibility with HTC 2.0 and 2.1 targets.

## Test and Build Signals

Build signals include layout compatibility with packed protocol structures and both HTC implementations compiling against the same table. Runtime signals include valid ready/connect/setup message exchange, correct endpoint assignment for WMI services, credit reports restoring TX flow, trailer lookahead chaining, endpoint stats updates, and clean stop/cleanup without queued packet leaks.
