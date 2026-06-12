# Research: sources/linux/drivers/net/wireless/ath/ath10k/htc.c

## Purpose

This file implements the ath10k host-target control (HTC) protocol runtime. HTC sits above HIF and below WMI/HTT services: it creates endpoints, sends and receives HTC-framed sk_buffs, handles target credit flow control, parses HTC trailers, negotiates service connections, and supports high-latency transmit bundling.

## Important APIs/data structures

- `ath10k_htc_init()` initializes endpoint state, the HTC lock, and the pseudo control endpoint.
- `ath10k_htc_wait_target()` waits for the target READY control message and records transmit credit size/count and bundle limits.
- `ath10k_htc_connect_service()` sends connect-service control messages, assigns endpoint state, maps HTC service IDs to HIF pipes, and installs endpoint callbacks.
- `ath10k_htc_start()` sends setup-complete, enables SDIO RX bundling parameters when applicable, and optionally connects the packet-log service.
- `ath10k_htc_send()` prepends an HTC header, consumes credits, maps DMA for non-HL buses, and submits a single SG item to HIF.
- `ath10k_htc_rx_completion_handler()` validates incoming HTC frames, processes trailers, trims trailer bytes, and dispatches payloads to endpoint RX callbacks.
- `ath10k_htc_process_trailer()` handles credit, lookahead, and lookahead-bundle records.
- HL helpers `ath10k_htc_send_hl()`, `ath10k_htc_setup_tx_req()`, and work handlers implement transmit bundling queues.

## Control flow

Initialization resets all endpoints to unused, configures endpoint 0 as a local control service, then waits for target readiness. Service connection builds an HTC control skb, sends it over endpoint 0, waits for `ctl_resp`, validates the response, fills `struct ath10k_htc_ep`, and asks HIF for upload/download pipe IDs.

Normal TX pushes an HTC header, checks credits when enabled, writes endpoint ID, payload length, credit-update flag, and sequence number, maps the skb for DMA on non-HL devices, and calls `ath10k_hif_tx_sg()`. On send failure it unmaps DMA, restores credits, and removes the HTC header.

RX completion strips the HTC header, validates endpoint and length, processes any trailer records from the end of the payload, removes trailer bytes, and passes non-empty payloads to `ep_rx_complete`. Control endpoint RX stores synchronous responses in `control_resp_buffer` and completes `ctl_resp`, or dispatches suspend-complete notifications.

HL TX enqueues skbs to endpoint queues. Workqueue processing either sends a single skb or packs multiple HTC-framed skbs into one bundle buffer with padding and `ATH10K_HTC_FLAG_SEND_BUNDLE`; completion work later reports completion for the original skbs.

## Dependencies

This file depends on `core.h`, `hif.h`, and `debug.h`, plus HTC definitions from `htc.h` via core includes. It uses HIF transport callbacks, DMA mapping APIs, Linux sk_buff queues, completions, workqueues, spinlocks, and trace/debug helpers. Packet-log RX integrates with `trace_ath10k_htt_pktlog()`.

## Integration points

WMI and HTT connect as HTC services and receive endpoint callbacks. HTT uses endpoint credit notifications and HL bundling setup. HIF invokes `ath10k_htc_tx_completion_handler()` and `ath10k_htc_rx_completion_handler()` when bus transfers complete. Bus-specific HIF implementations provide service-to-pipe mapping and SG transmission. SDIO-specific setup-complete fields enable bundled RX.

## Risks

Credit accounting is central: mismatched consume/release paths can stall TX or overrun target credits. HTC trailer parsing must reject malformed lengths to avoid corrupting payload handling. DMA unmap timing includes a hardware workaround for delayed unmap on a specific upload pipe. Control response synchronization assumes only one in-flight HTC control transaction. HL bundle paths manipulate original skb headers and queues, so error paths must restore skbs correctly before requeueing.

## Test/build signals

Build signals include exported HTC symbols resolving for HIF, HTT, and WMI users. Runtime signals include target READY reception, successful WMI/HTT service connection, stable TX credit updates, RX trailer handling without "bad trailer" dumps, packet-log service connection when supported, and HL bundle queue draining on high-latency devices. Timeout logs in `ath10k_htc_wait_target()` or `ath10k_htc_connect_service()` indicate boot/control-path failures.
