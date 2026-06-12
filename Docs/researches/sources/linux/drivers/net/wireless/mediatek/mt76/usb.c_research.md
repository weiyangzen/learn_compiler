# Research: sources/linux/drivers/net/wireless/mediatek/mt76/usb.c

## Purpose
This file implements the shared mt76 USB bus backend: vendor register access, bulk endpoint discovery, RX/TX URB allocation and submission, scatter-gather support, queue ops, worker setup, and queue teardown.

## Important APIs/Data Structures
Exports include `__mt76u_vendor_request`, `mt76u_vendor_request`, `___mt76u_rr`, `___mt76u_wr`, `mt76u_read_copy`, `mt76u_single_wr`, `mt76u_alloc_mcu_queue`, `mt76u_stop_rx`, `mt76u_resume_rx`, `mt76u_stop_tx`, `mt76u_queues_deinit`, `mt76u_alloc_queues`, `__mt76u_init`, and `mt76u_init`. It uses `struct mt76_usb`, `struct mt76_queue`, URBs, scatterlists, page-pool buffers, and `usb_queue_ops`.

## Control Flow
Register reads/writes run as serialized USB vendor requests with retry and removal detection. Initialization allocates control buffers, discovers bulk endpoints, enables optional SG, and starts RX/status workers. RX allocates URBs and page-pool buffers, submits bulk IN transfers, processes completed URBs into SKBs, refills buffers, and resubmits. TX prepares SKBs through driver callbacks, maps them into URBs or SG lists, submits bulk OUT transfers, and completes through the status worker.

## Dependencies
Dependencies include Linux USB APIs, mt76 DMA/page-pool helpers, mac80211 RX/TX status APIs, `usb_trace.h`, and driver callbacks such as `tx_prepare_skb`, `rx_skb`, `rx_check`, and `tx_status_data`.

## Integration Points
USB mt76 chip drivers call `mt76u_init` and queue allocation helpers to receive a complete bus implementation under shared mt76 TX scheduling.

## Risks
URB lifecycle is error-prone during removal, suspend, and stop paths. SG buffer ownership, page-pool recycling, endpoint mapping, and status worker ordering must be correct to avoid leaks, double frees, or stuck TX.

## Test/Build Signals
Signals include successful endpoint discovery, RX URB trace activity, TX URB submissions, no repeated vendor request failures, clean stop/resume, and no pending TX timeout logs.
