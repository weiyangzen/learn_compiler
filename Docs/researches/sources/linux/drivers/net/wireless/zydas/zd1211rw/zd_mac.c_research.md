# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/zd_mac.c

## Purpose
`zd_mac.c` is the mac80211 adapter for the ZD1211RW driver. It defines supported 2.4 GHz channels and rates, allocates/registers the `ieee80211_hw` private state, implements `ieee80211_ops`, translates TX/RX metadata between mac80211 and ZD firmware formats, manages ACK tracking, beacon programming, multicast filtering, regulatory hints, and LED/beacon housekeeping work.

## Important APIs and Data Structures
Primary public functions include `zd_mac_alloc_hw()`, `zd_mac_clear()`, `zd_mac_preinit_hw()`, `zd_mac_init_hw()`, `zd_mac_rx()`, `zd_mac_tx_failed()`, `zd_mac_tx_to_dev()`, `zd_op_start()`, `zd_op_stop()`, and `zd_restore_settings()`. Important tables are `zd_rates`, `zd_retry_rates`, `zd_channels`, and `reg_alpha2_map`. The runtime state is `struct zd_mac`, with `struct zd_chip`, mac80211 pointers, lock-protected filter/beacon/channel state, an ACK wait queue, and delayed work items.

## Control Flow
`zd_mac_alloc_hw()` sets mac80211 capabilities, supported bands, queue parameters, and local work items. Start flow initializes USB firmware if needed, enables USB interrupts, programs basic rates/filter/multicast hash, turns radio on, enables RX/TX, enables hardware interrupts, and starts housekeeping. TX pushes a `struct zd_ctrlset`, computes firmware lengths/rates, submits via USB, and later reports status through ACK matching or retry-failure interrupts. RX strips PLCP/status trailers, maps signal/rate/channel into `ieee80211_rx_status`, filters ACKs for internal status handling, pads QoS/A4 frames when needed, and submits packets to mac80211. Beacon flow writes beacons into device FIFO, handles next-beacon interrupts, and has a watchdog for stalled beacon interrupts.

## Dependencies
It depends on `zd_chip.c` for register/RF operations, `zd_usb.c` for transfer completion callbacks, `zd_mac.h` for firmware frame structures and private state, and mac80211/cfg80211 APIs for interfaces, rates, filters, beacons, and regulatory hints.

## Integration Points
USB interrupt completion calls `zd_mac_tx_failed()` and schedules `process_intr`. USB RX completion calls `zd_mac_rx()`. USB TX completion calls `zd_mac_tx_to_dev()`. The `ieee80211_ops` table binds this file to mac80211 lifecycle, TX, filter, BSS, channel, and TSF callbacks.

## Risks
ACK tracking is queue-order and address/rate dependent; races or missed retry interrupts can produce incorrect TX status. Beacon programming has a semaphore timeout path that resets the USB device, so regressions can become disruptive. Filter flags are partly read without locking by design. The current snapshot shows apparent syntax/build hazards: `set_rx_filter()` begins with a duplicated `{`, and `zd_calc_tx_length_us()` declares `u32 divisor` twice in one scope.

## Test/Build Signals
Build signals include successful compilation against current mac80211 callback signatures. Runtime signals include interface add/remove for station/AP/adhoc/mesh, TX status delivery with ACK and no-ACK frames, RX of good and failed-FCS frames under filter changes, multicast IPv6 behavior, beacon updates in AP mode, and watchdog-free operation under sustained traffic.
