# Research: sources/linux/drivers/net/wireless/silabs/wfx/scan.c

## Purpose
`scan.c` implements hardware scan and remain-on-channel support using firmware scan commands.

## Important APIs/Data Structures
Public functions include `wfx_hw_scan_work()`, `wfx_hw_scan()`, `wfx_cancel_hw_scan()`, `wfx_scan_complete()`, `wfx_remain_on_channel_work()`, `wfx_remain_on_channel()`, and `wfx_cancel_remain_on_channel()`. VIF fields store scan request, completion, abort state, and ROC channel/duration.

## Control Flow
`wfx_hw_scan()` stores the request and schedules work. The worker locks configuration and scan state, aborts any join in progress, uploads the probe request template, groups channels with compatible power/NO_IR flags, locks/flushed TX, sends scan commands, waits for scan-complete indications, and reports completion to mac80211. Remain-on-channel reuses a one-channel scan command.

## Dependencies
It depends on mac80211 scan/ROC APIs, WFX HIF scan commands, MIB template/output-power helpers, TX flush/lock logic, and station reset behavior.

## Integration Points
Registered through `ieee80211_ops` in `main.c` and completed by HIF scan-complete indications in `hif_rx.c`.

## Risks
Scan serialization blocks normal TX and ignores RX filters. Timeouts must stop firmware scans and unlock TX. ROC requires firmware API 3.10 or newer. Join-in-progress reset during scan can disrupt association attempts.

## Test/Build Signals
Signals include successful `iw scan`, cancellation behavior, ROC ready/expired callbacks, scan during association, and no TX lock imbalance after scan errors.
