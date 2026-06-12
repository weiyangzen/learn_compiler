# Research: sources/linux/drivers/net/wireless/silabs/wfx/data_tx.c

## Purpose
`data_tx.c` implements mac80211 TX handling, firmware retry-policy caching, HIF TX request construction, TX confirmation processing, and flush behavior.

## Important APIs/Data Structures
Public functions include `wfx_tx_policy_init()`, `wfx_tx_policy_upload_work()`, `wfx_tx()`, `wfx_tx_confirm_cb()`, `wfx_flush()`, and SKB helper accessors. It uses `struct wfx_tx_policy_cache`, `struct wfx_tx_policy`, `struct wfx_tx_priv`, and firmware `struct wfx_hif_req_tx`/`cnf_tx`.

## Control Flow
`wfx_tx()` selects a WFX VIF, drops firmware-offloaded BA actions, and calls `wfx_tx_inner()`. That function fixes retry rates, reserves tailroom for ICV/MIC, prepends HIF headers, assigns packet IDs and retry policy indexes, queues the SKB, and requests BH TX. Confirmations lookup pending SKBs by packet ID, fill mac80211 status/retry counts, release retry policies, and report status.

## Dependencies
It depends on mac80211 TX metadata, WFX queues, BH scheduling, debug traces, MIB retry-policy uploads, and firmware rate encodings.

## Integration Points
This file bridges mac80211 TX callbacks, queue arbitration, firmware HIF TX, and TX status reporting back to mac80211.

## Risks
SKB headroom/tailroom, alignment, retry-policy reference counts, packet ID uniqueness, and queue ID inversion are all correctness-sensitive. Incorrect flush behavior can leak SKBs or report stale TX status.

## Test/Build Signals
Signals include successful traffic with ACK status, retries visible to rate control, AP multicast-after-DTIM delivery, flush during interface teardown, and no pending-frame leaks.
