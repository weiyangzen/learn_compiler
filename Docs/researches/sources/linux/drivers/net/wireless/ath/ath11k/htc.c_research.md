# Research: sources/linux/drivers/net/wireless/ath/ath11k/htc.c

## Purpose
`htc.c` implements the ath11k HTC transport protocol layer that sits above CE pipes and below WMI/HTT service clients. It allocates HTC skbs, adds/removes HTC headers, manages endpoint state, handles target-ready and service-connect control messages, tracks optional TX credit flow control, processes credit trailers, and dispatches TX/RX completions to endpoint callbacks.

## Important APIs/Data Structures
Public APIs implemented here include `ath11k_htc_alloc_skb()`, `ath11k_htc_send()`, `ath11k_htc_tx_completion_handler()`, `ath11k_htc_rx_completion_handler()`, `ath11k_htc_wait_target()`, `ath11k_htc_connect_service()`, `ath11k_htc_start()`, and `ath11k_htc_init()`.

Important internal helpers include `ath11k_htc_build_tx_ctrl_skb()`, `ath11k_htc_prepare_tx_skb()`, `ath11k_htc_process_credit_report()`, `ath11k_htc_process_trailer()`, `ath11k_htc_suspend_complete()`, `htc_service_name()`, `ath11k_htc_reset_endpoint_states()`, `ath11k_htc_get_credit_allocation()`, and `ath11k_htc_setup_target_buffer_assignments()`.

The file manipulates `struct ath11k_htc`, `struct ath11k_htc_ep`, HTC control message structures, endpoint callbacks, `sk_buff`, DMA mappings stored in `ATH11K_SKB_CB`, and CE send/poll routines.

## Control Flow
Initialization resets endpoint state, derives the number of WMI endpoints from preferred hardware mode, connects the pseudo control service on endpoint zero, then initializes the control-response completion. Target wait blocks for a READY control response, optionally polls CE engines on timeout, validates credit count/size, applies a shadow-register hardware quirk, and allocates target credits among WMI control services.

Service connection handles endpoint zero as a special local pseudo-service. For other services, it builds a CONNECT_SERVICE control skb, sets receive-credit allocation and credit-flow flags, sends it on endpoint zero, waits for the response completion, validates status and assigned endpoint, configures endpoint state/callbacks, maps service to CE pipes via HIF, and disables endpoint credit flow when requested or unsupported.

Transmit flow pushes an HTC header, checks and consumes credits when credit flow is enabled, fills endpoint id/payload length/credit-update flag/sequence number, DMA maps the skb, and sends it through `ath11k_ce_send()`. Error paths unmap DMA, restore credits, notify credit waiters, and pull the header back.

Receive completion removes the HTC header, validates endpoint and payload length, processes optional trailer records for credit reports, handles endpoint-zero control messages by copying them into `control_resp_buffer` and completing `ctl_resp`, dispatches suspend/wakeup messages, or calls the endpoint RX callback for data endpoints. TX completion looks up the endpoint callback by skb control block endpoint id and either invokes it or frees the skb.

Start builds and sends SETUP_COMPLETE_EX, setting global credit-flow disable when hardware parameters disable credit flow.

## Dependencies
The file includes Linux skb and ctype headers plus `debug.h` and `hif.h`. It depends on definitions from `htc.h`, `core.h`, CE helpers such as `ath11k_ce_send()`, `ath11k_ce_poll_send_completed()`, `ath11k_ce_per_engine_service()`, DMA mapping APIs, completions, spinlocks, hardware parameters, WMI hardware mode constants, and ath11k debug/warn/error logging.

## Integration Points
HTC is the service multiplexer for WMI, HTT, NMI, IPA, pktlog, and control services. It relies on HIF for service-to-pipe mapping and on CE for actual packet transfer. WMI/HTT users connect services through this layer and provide endpoint callbacks. Core power-management code observes HTC suspend completion flags. Target readiness and setup-complete messages are part of device bring-up.

## Risks
Credit accounting is protected by `tx_lock`, but callbacks can be invoked after temporarily dropping the lock, so endpoint state lifetime must remain valid. `ath11k_htc_send()` indexes `htc->endpoint[eid]` before validating `eid`, making caller-side endpoint validation important. Trailer parsing validates header and record lengths, but malformed firmware data can still cause packet drops and lost credits. Control-response handling assumes only expected endpoint-zero messages arrive during waits; unsolicited control messages are treated as warnings or fatal sequencing problems. DMA mapping and CE send errors require exact rollback to avoid leaked mappings or lost credits.

## Test/Build Signals
Build signals include consistency with HTC structures in `htc.h` and CE/HIF APIs. Runtime signals include receiving HTC READY, successful WMI/HTT service connections, correct endpoint-to-pipe mappings, setup-complete delivery, stable TX credit reports, no service-connect timeouts, and successful suspend complete/nack handling. Useful tests include device boot, WMI command exchange, HTT data service traffic, credit-flow-enabled and disabled targets, and CE polling fallback after initial ready timeout.
