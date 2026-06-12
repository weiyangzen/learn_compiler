# Research: sources/linux/drivers/net/wireless/ath/ath12k/htc.c

## Purpose
`htc.c` implements the Host Target Communications control layer for ath12k. It manages HTC endpoints, control-message exchange, service connection, TX credit accounting, trailer credit reports, suspend notifications, and dispatch of received HTC payloads to service callbacks.

## Important APIs/data structures
Public APIs are `ath12k_htc_alloc_skb()`, `ath12k_htc_send()`, `ath12k_htc_rx_completion_handler()`, `ath12k_htc_wait_target()`, `ath12k_htc_connect_service()`, `ath12k_htc_start()`, and `ath12k_htc_init()`. Key structures are `ath12k_htc`, `ath12k_htc_ep`, HTC headers/messages, service request/response records, and credit reports.

## Control flow
Initialization resets endpoint state, determines WMI endpoint count from preferred hardware mode, and connects the pseudo control service on EP0. Target wait consumes a READY control response, records total credits and credit size, then divides credits among WMI control services. Service connection sends an EP0 connect request, waits for response, validates status/endpoint/message size, maps service to HIF pipes, installs callbacks, and optionally disables credit flow control. RX completion strips HTC headers, validates length, processes trailers for credit reports, handles EP0 control events, or dispatches payloads to endpoint RX callbacks.

## Dependencies
The file includes Linux skb/ctype headers plus `debug.h` and `hif.h`. It depends on CE send/completion polling, DMA mapping, completions, spinlocks, HIF service-to-pipe mapping, WMI hardware mode state, and ath12k device flags.

## Integration points
WMI and HTT services connect through HTC endpoints and callbacks. CE transports HTC frames over UL/DL pipes. Power management consumes suspend complete/NACK events. TX wakeups are driven by credit callbacks after trailer credit reports or send rollback.

## Risks
Credit accounting and control-response completion ordering are sensitive. `ath12k_htc_send()` pushes a header and must pull it back on failure. EP0 unsolicited handling treats overlapping control messages as fatal-ish warning paths. Service connection must match firmware endpoint IDs and max message size, or later callbacks route incorrectly.

## Test/build signals
Signals include receiving HTC READY within timeout, successful WMI/HTT service connections, sane credit allocation, no service connect timeouts, working suspend complete notifications, and no invalid EID/trailer/length warnings under traffic.
