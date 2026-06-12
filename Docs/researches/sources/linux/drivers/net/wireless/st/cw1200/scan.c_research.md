# Research: sources/linux/drivers/net/wireless/st/cw1200/scan.c

## Purpose
This file implements hardware scan handling for CW1200, including normal mac80211 scans, scan chunking, timeout handling, recent-scan sleep suppression, and a direct probe request workaround.

## Important APIs/data structures
Public functions are `cw1200_hw_scan`, `cw1200_scan_work`, `cw1200_scan_timeout`, `cw1200_clear_recent_scan_work`, `cw1200_scan_complete_cb`, `cw1200_scan_failed_cb`, and `cw1200_probe_work`. It operates on `struct cw1200_scan`, `struct wsm_scan`, `struct wsm_scan_ch`, probe request template frames, scan semaphores, and delayed work.

## Control flow
`cw1200_hw_scan` validates state, builds a probe request template, locks scan/configuration, programs firmware probe responder/template state, locks TX, records scan request/channel iterators, and queues scan work. `cw1200_scan_work` groups compatible channels into WSM scan commands, adjusts output power, switches STA scans to background, and completes by restoring PM/filter/listening state and notifying mac80211. Completion/failure callbacks cancel the timeout and queue timeout work for unified completion. The direct-probe path extracts a pending probe frame, uploads it as a template, runs a one-channel scan, marks ACK, and removes the queued frame.

## Dependencies
It depends on mac80211 scan/probe helpers, WSM scan/template/output-power commands, PM stay-awake, STA listening/filtering helpers, queue lookup/removal, and TX locking.

## Integration points
`main.c` wires `cw1200_hw_scan` into `ieee80211_ops` and initializes work items. WSM event handling calls scan complete/failure callbacks. PM code suspends and resumes scan delayed work.

## Risks
Scan and join/unjoin interactions are delicate: scans are rejected during joining, can force join timeout, and can delay unjoin/link-loss handling. Scan lock ownership spans asynchronous work. Direct probe mutates SKB contents temporarily.

## Test/build signals
Runtime signals are mac80211 scan completion with correct aborted status, timeout recovery via `wsm_stop_scan`, restored output power/listening state, recent-scan clearing after one second, and direct probe ACK behavior.
