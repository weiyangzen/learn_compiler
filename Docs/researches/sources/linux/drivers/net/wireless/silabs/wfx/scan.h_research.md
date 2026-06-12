# Research: sources/linux/drivers/net/wireless/silabs/wfx/scan.h

## Purpose
`scan.h` declares WFX mac80211 scan and remain-on-channel APIs plus their workqueue handlers.

## Important APIs/Data Structures
It declares scan work, scan callback, cancel, firmware completion callback, ROC work, ROC start, and ROC cancel functions.

## Control Flow
mac80211 calls `wfx_hw_scan()` or `wfx_remain_on_channel()`, which schedule work; HIF RX calls `wfx_scan_complete()` when firmware indicates completion.

## Dependencies
It includes mac80211 and forward-declares WFX structures.

## Integration Points
Used by `main.c` for ops registration, `sta.c` for interface initialization, and `hif_rx.c` for scan completion dispatch.

## Risks
Work handlers rely on initialized VIF work/completion fields from `wfx_add_interface()`.

## Test/Build Signals
Signals include scan callback compilation and runtime scan/ROC completion through mac80211.
