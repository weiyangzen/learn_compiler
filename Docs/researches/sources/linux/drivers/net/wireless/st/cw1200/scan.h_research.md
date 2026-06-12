# Research: sources/linux/drivers/net/wireless/st/cw1200/scan.h

## Purpose
This header declares CW1200 scan state and scan-related entry points used by mac80211 callbacks, WSM callbacks, PM, and workqueue setup.

## Important APIs/data structures
`struct cw1200_scan` stores the scan semaphore, scan work, timeout work, active cfg80211 request, channel iterator pointers, WSM SSID array, output power, status, atomic in-progress flag, direct probe delayed work, and direct-probe marker. Public functions cover hardware scan start, work execution, timeout, recent-scan clearing, WSM complete/failure callbacks, and direct probe work.

## Control flow
The header defines the state that `scan.c` advances asynchronously from mac80211 request to WSM scan chunks to completion. `in_progress` and `lock` coordinate normal scan, direct probe, suspend, and stop paths.

## Dependencies
It includes Linux semaphore support and local `wsm.h`, and forward-declares SKB, cfg80211 scan request, channel, mac80211 HW, and work structures.

## Integration points
`struct cw1200_common` embeds `struct cw1200_scan`. `main.c` initializes its work items. `sta.c` and PM code inspect scan state to delay join/unjoin or suspend operations.

## Risks
The `begin/curr/end` channel pointers reference the active cfg80211 request and are valid only while `req` is active. Any asynchronous user must hold the intended scan lock/serialization.

## Test/build signals
Build signals are prototype agreement with `scan.c`. Runtime signals are serialized scan attempts, correct timeout work execution, and no use of stale scan request pointers after completion.
