# Research: sources/linux/drivers/net/wireless/silabs/wfx/queue.h

## Purpose
`queue.h` declares WFX TX queue state and queue-management APIs.

## Important APIs/Data Structures
`struct wfx_queue` contains `normal`, `cab`, and `offchan` SKB queues, a `pending_frames` atomic, and a priority weight. The API covers TX locking/flushing, queue initialization/empty checks/drop/put/get, pending-frame lookup/drop/delay, and CAB presence.

## Control Flow
Data TX enqueues SKBs, BH dequeues HIF messages, confirmations retrieve pending SKBs, and flush/teardown paths drain or drop queues through this API.

## Dependencies
It includes SKB and atomic headers and forward-declares WFX device/VIF structures.

## Integration Points
Used by `wfx.h`, `queue.c`, `data_tx.c`, `bh.c`, and station/AP logic.

## Risks
Queue ownership and SKB lifetime are cross-module concerns. Callers must ensure dropped SKBs are eventually reported to mac80211.

## Test/Build Signals
Signals include successful TX queue compilation, traffic tests across ACs, AP CAB handling, and teardown without pending SKB warnings.
