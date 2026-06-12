# Research: sources/linux/drivers/net/wireless/mediatek/mt76/util.h

## Purpose
This header declares common mt76 utility helpers and inline worker/WCID/SKB helpers shared by mt76 bus and chip drivers.

## Important APIs/Data Structures
Key definitions include `struct mt76_worker`, worker state bits `MT76_WORKER_SCHEDULED` and `MT76_WORKER_RUNNING`, `MT76_INCR`, WCID mask setters/clearers, `mt76_skb_set_moredata`, and inline worker helpers `mt76_worker_setup`, `mt76_worker_schedule`, `mt76_worker_disable`, `mt76_worker_enable`, and `mt76_worker_teardown`.

## Control Flow
Inline worker helpers create kthreads running `__mt76_worker_fn`, set scheduling bits, wake workers, park/unpark them, and stop them during teardown. `mt76_skb_set_moredata` directly toggles the 802.11 More Data bit in the frame header.

## Dependencies
Dependencies include Linux SKB, bitfield/bitops, mac80211 headers, and the `__mt76_worker_fn` implementation in `util.c`.

## Integration Points
Bus implementations use these workers for USB/SDIO RX, TX status, and stats paths. TX power-save paths use `mt76_skb_set_moredata`, and station management uses WCID bit helpers.

## Risks
The worker API is minimal and leaves synchronization to callers. Scheduling while a worker is parked or after teardown must be guarded by the task pointer checks here, but shared state manipulated by worker callbacks still needs external locking.

## Test/Build Signals
Build validates inline users. Runtime signals include correctly named kthreads, successful park/unpark during suspend/stop, and worker callbacks firing after schedule calls.
