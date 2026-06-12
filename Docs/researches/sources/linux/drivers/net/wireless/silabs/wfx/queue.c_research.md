# Research: sources/linux/drivers/net/wireless/silabs/wfx/queue.c

## Purpose
`queue.c` manages software TX queues between mac80211 TX submission and BH-driven firmware transmission.

## Important APIs/Data Structures
It operates on `struct wfx_queue` normal, CAB, and off-channel queues plus per-queue `pending_frames`. Public APIs cover TX lock/unlock/flush, queue initialization/drop/put/get, pending SKB lookup/drop, delay reporting, and CAB detection.

## Control Flow
`wfx_tx_queues_put()` enqueues SKBs by off-channel, after-DTIM CAB, or normal class. `wfx_tx_queues_get()` refuses when TX locked, selects a fair queue by pending-frame weight and priority, prioritizes off-channel frames, blocks normal traffic during scans, handles CAB only after DTIM permission, moves selected SKBs to the global pending queue, timestamps them, and returns the HIF message to BH.

## Dependencies
It depends on SKB queues, atomic counters, mac80211 queue mappings, WFX VIF iteration, data TX helpers, BH scheduling, and traces.

## Integration Points
This file bridges `data_tx.c` enqueueing, `bh.c` firmware transmission, and `data_tx.c` confirmation lookup.

## Risks
Pending-frame counters must be decremented exactly once on confirmation or frozen-chip drop. TX locks are used during scans, retry-policy uploads, and flushes; imbalance can deadlock TX. CAB handling affects AP multicast delivery.

## Test/Build Signals
Signals include AP multicast delivery after DTIM, off-channel TX during remain-on-channel, flush on teardown, no pending counter warnings, and no stuck-frame dumps under normal traffic.
