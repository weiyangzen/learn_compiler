# Research: sources/linux/drivers/net/wireless/ath/ath6kl/htc_pipe.c

## Purpose

`htc_pipe.c` implements the pipe-backed HTC transport, used by HIF implementations that move skb messages over logical upload/download pipes. It preserves the HTC frame, service, endpoint, credit, and trailer protocol while adapting TX/RX completion to HIF pipe callbacks and skb ownership rules.

## Important APIs and Data Structures

The exported attach point is `ath6kl_htc_pipe_attach()`, which installs `ath6kl_htc_pipe_ops`. The operation table provides lifecycle, service connection, TX, stop/cleanup, flushing, RX-buffer, credit setup, and pipe-specific TX/RX completion functions. Internal TX helpers include `htc_try_send()`, `get_htc_packet_credit_based()`, `get_htc_packet()`, `htc_issue_packets()`, `htc_lookup_tx_packet()`, and `ath6kl_htc_pipe_tx_complete()`. RX helpers include `ath6kl_htc_pipe_rx_complete()`, `htc_process_trailer()`, packet-container pool helpers, and control-message polling helpers.

Pipe-specific endpoint fields are `pipeid_ul`, `pipeid_dl`, `tx_lookup_queue`, and `tx_credit_flow_enabled`. Target pipe state includes a fixed pool of `htc_packet` containers for RX adaptation, a cached control response buffer, and per-service TX credit allocation entries.

## Control Flow

Creation allocates the HTC target, initializes endpoint states, preallocates RX packet containers, allocates `ath6kl_device`, and asks HIF for default endpoint-0 pipes. `wait_target` waits for a control response delivered by RX completion, validates the ready message, records target credits, computes per-service TX credit allocations, and connects the pseudo control endpoint. Service connection optionally sends an HTC connect request on endpoint 0, waits for the cached response, validates it, initializes the endpoint, maps service ID to HIF pipes, and can disable credit flow control when requested.

TX queues packets with `ath6kl_htc_pipe_tx()`, enforces max queue depth and `tx_full` callbacks in `htc_try_send()`, consumes either target credits or HIF pipe queue resources, pushes an HTC header onto the skb, records the packet in `tx_lookup_queue`, and submits it through `ath6kl_hif_pipe_send()`. HIF TX completion calls `ath6kl_htc_pipe_tx_complete()`, which parses endpoint ID from the skb header, finds the matching HTC packet, restores skb state, completes upward, and retries queued sends when not credit-controlled.

RX completion parses the HTC header from the received skb, validates endpoint and payload length, processes trailer credit records, caches endpoint-0 control responses before setup completes, or wraps data skbs in temporary HTC packet containers for endpoint RX callbacks. Stop flushes RX/TX queues, resets endpoint states, and clears setup-complete state.

## Dependencies

The file depends on `core.h`, `debug.h`, `hif-ops.h`, HTC protocol definitions, HIF pipe operations, skbuff APIs, Linux locking/list helpers, and unaligned/endian helpers through included headers. It relies on the HIF pipe provider for default pipe discovery, service-to-pipe mapping, pipe queue availability, and send completion callbacks.

## Integration Points

Core selects this transport through `ath6kl_htc_pipe_attach()`. USB-style HIF code integrates by calling the generic HTC `tx_complete` and `rx_complete` operation entries. WMI/data layers connect services and receive callbacks through the common HTC endpoint callback contract. Credit reports in RX trailers reopen target-credit-controlled TX queues.

## Risks

TX completion requires matching an skb to a packet in `tx_lookup_queue`; missing or flushed packets produce lookup failures. Control receive is polled with a timeout and depends on RX completion caching endpoint-0 messages before setup complete. RX packet containers are a fixed pool, so bursts can fail with `-ENOMEM`. skb header push/pull state is tracked with `HTC_FLAGS_TX_FIXUP_NETBUF`; missed restoration can corrupt upper-layer skb expectations. Some operations are stubs or minimal in pipe mode, such as `activity_changed()` and `credit_setup()`. The code also guards an initialization race where RX completion can arrive before `ar->htc_target` is set.

## Test and Build Signals

Runtime signals include target ready message reception, service-to-pipe mapping, setup-complete TX, TX completion lookup success, credit trailer processing, queued TX restart after credits or pipe resources return, endpoint-0 control response timeout behavior, RX data callback delivery, and clean flush/stop. Stress cases should cover queue overflow, disabled credit flow, HIF send `-ENOMEM`, RX before target initialization, invalid endpoint IDs, malformed trailers, fixed packet-container exhaustion, and concurrent TX completion with flush.
