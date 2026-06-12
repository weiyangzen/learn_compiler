# Research: sources/linux/drivers/net/wireless/mediatek/mt76/util.c

## Purpose
This file provides shared mt76 utility implementations for register polling, WCID allocation, RSSI aggregation, and the generic mt76 worker thread loop.

## Important APIs/Data Structures
Exports include `__mt76_poll`, `____mt76_poll_msec`, `mt76_wcid_alloc`, `mt76_get_min_avg_rssi`, and `__mt76_worker_fn`. It operates on `struct mt76_dev`, `struct mt76_wcid`, `struct mt76_worker`, WCID masks, and EWMA RSSI fields.

## Control Flow
Polling helpers repeatedly read a register until masked bits match the expected value or timeout. WCID allocation scans bit masks for the first free slot. RSSI aggregation walks active WCIDs under RCU, updates inactive counts, and returns the most negative average RSSI for a PHY. The worker loop sleeps until scheduled, handles park/stop requests, runs the registered worker function, and clears running state.

## Dependencies
Dependencies include mt76 register access, Linux bit operations, RCU/spinlocks, kthreads, scheduling primitives, and EWMA signal helpers.

## Integration Points
These helpers are used across bus backends, chip drivers, TX/RX scheduling, calibration, and station management.

## Risks
Polling uses fixed sleep intervals and may hide slow hardware paths if timeout values are wrong. Worker state bits must be paired with schedule/disable/teardown helpers to avoid missed work or running after teardown.

## Test/Build Signals
Runtime signals include successful hardware ready polls, allocated WCIDs without duplicates, worker threads named `mt76-*`, and no timeout logs from common poll users.
