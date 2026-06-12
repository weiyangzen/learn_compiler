# Research: sources/linux/drivers/net/wireless/ath/ath6kl/htc_mbox.c

## Purpose

`htc_mbox.c` implements the mailbox-backed HTC transport, used with SDIO-style HIF. It manages target credits, endpoint service connections, control buffers, TX queuing, TX/RX bundling through HIF scatter requests, synchronous mailbox RX, trailer parsing, RX buffer flow control, startup handshake, stop/reset, and installation of mailbox HTC operations.

## Important APIs and Data Structures

The exported attach point is `ath6kl_htc_mbox_attach()`, which installs `ath6kl_htc_mbox_ops`. The operation table provides create, wait target, start, connect service, TX, stop, cleanup, flush, activity, RX-buffer, add-RX-buffer, and credit-setup methods. Important internal helpers include `ath6kl_credit_*()` for credit distribution, `ath6kl_htc_tx_prep_pkt()`, `ath6kl_htc_tx_issue()`, `ath6kl_htc_tx_bundle()`, `ath6kl_htc_rx_alloc()`, `ath6kl_htc_rx_fetch()`, `ath6kl_htc_rx_process_hdr()`, `htc_proc_trailer()`, `htc_wait_for_ctrl_msg()`, and `ath6kl_htc_mbox_conn_service()`.

Key state lives in `struct htc_target`, `struct htc_endpoint`, `struct htc_endpoint_credit_dist`, `struct hif_scatter_req`, and the control buffer queues `free_ctrl_txbuf` and `free_ctrl_rxbuf`.

## Control Flow

Creation allocates `htc_target` and `ath6kl_device`, initializes locks/lists, runs common HIF setup, and allocates control buffers through `ath6kl_htc_reset()`. `wait_target` polls endpoint 0 for an HTC ready message, records credit count/size and HTC version, configures bundling if supported, and connects the pseudo control endpoint. Service connection sends an HTC connect message on endpoint 0, waits for a response, validates the assigned endpoint, and initializes endpoint callbacks, queue limits, credit fields, and drop thresholds.

TX begins in `ath6kl_htc_mbox_tx()`, queues the packet, and drains through `ath6kl_htc_tx_from_queue()`. Credit checks may seek credits from free or lower-priority pools. Eligible packets are prepared with HTC headers and sent either individually through HIF async write or as scatter bundles. Completion restores packet state, returns credits on failure, returns scatter requests to HIF, and calls upper-layer TX completion.

RX begins when HIF passes a mailbox lookahead into `ath6kl_htc_rxmsg_pending_handler()`. HTC allocates packet buffers, optionally fetches bundles with scatter, processes headers and trailers, updates credits/lookaheads, completes packets to endpoint callbacks, refills watermarks, and blocks target RX through HIF when host buffers are unavailable. Startup uses synchronous endpoint-0 control receives; runtime uses interrupt-driven mailbox lookaheads.

## Dependencies

The file depends on `core.h`, `hif.h`, `debug.h`, `hif-ops.h`, `trace.h`, unaligned access helpers, HIF mailbox addresses, HTC protocol structures, WMI service IDs, target credit sizes, and common list/spinlock/skbuff APIs. It uses debugfs-visible credit stats via structures from `htc.h`.

## Integration Points

Common HIF calls this file through `ath6kl_htc_rxmsg_pending_handler()` when mailbox data is pending. Core selects this implementation through `ath6kl_htc_mbox_attach()`. WMI/data layers connect services through the generic HTC ops table and provide endpoint callbacks. HIF scatter support controls whether TX/RX bundling is enabled. Recovery and debug code integrate through HIF crash handling, firmware logs, credit stats, and endpoint stats.

## Risks

Credit distribution is priority-sensitive and lock-sensitive; mistakes can starve endpoints or overdraw credits. TX/RX bundling depends on target credit size, block size, extended mailbox range, scatter request limits, and correct padding; bad alignment can corrupt target credit buffers. RX buffer starvation intentionally disables target RX interrupts and must be re-enabled when buffers return. Control buffer allocation/reset paths must avoid leaks across stop/reset. Trailer parsing trusts packed firmware records after validation, so length checks are critical. Several error paths return `-ENOMEM` for protocol failures, which can blur diagnostics.

## Test and Build Signals

Runtime signals include HTC ready handshake, service connection responses, setup-complete delivery, interrupt unmasking, credit initialization, TX queue drain, TX completion callbacks, RX lookahead chaining, trailer credit processing, RX-buffer starvation/recovery, and clean stop with flushed TX/RX queues. Stress cases should cover no credits, high-priority credit reclaim, scatter resource exhaustion, bundle padding edge cases, invalid lookahead endpoint, oversized payloads, firmware assert interrupts, and repeated stop/start cycles.
