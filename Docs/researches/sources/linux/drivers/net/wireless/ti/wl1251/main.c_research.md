# Research: sources/linux/drivers/net/wireless/ti/wl1251/main.c

## Purpose
`main.c` is the wl1251 legacy driver core. It owns firmware/NVS loading, chip wakeup, mac80211 operation callbacks, interrupt work dispatch, key/filter/scan/BSS handling, MAC address discovery, hardware allocation, registration, and teardown.

## Important APIs/Data Structures
Public APIs are `wl1251_alloc_hw()`, `wl1251_free_hw()`, `wl1251_init_ieee80211()`, `wl1251_enable_interrupts()`, and `wl1251_disable_interrupts()`. Important local structures include `wl1251_ops` (`struct ieee80211_ops`), rate/channel tables, and multicast filter parameters. Shared state is `struct wl1251` from `wl1251.h`.

## Control Flow
Startup flows through bus probe into `wl1251_init_ieee80211()`, then mac80211 calls `wl1251_op_start()`: wake chip, boot firmware, run `wl1251_hw_init()`, program station ID, and mark state ON. IRQs queue `wl1251_irq_work()`, which wakes ELP, masks interrupts, reads/normalizes interrupt status, dispatches RX/TX/event handlers, then restores masks and schedules sleep. Stop cancels work, flushes TX, powers off, and resets state fields.

## Dependencies
This file depends on firmware APIs, mac80211/cfg80211, `boot.h`, `cmd.h`, `event.h`, `tx.h`, `rx.h`, `ps.h`, `init.h`, `debugfs.h`, `io.h`, and `reg.h`.

## Integration Points
SPI/SDIO probes call allocation and IEEE80211 init. mac80211 calls all `wl1251_ops` entries. ACX/command files provide the firmware programming surface. Debugfs is initialized after registration.

## Risks
The file mixes lifecycle, firmware, and mac80211 policy, so lock ordering and state transitions are critical. Several paths wake ELP and must sleep it again. NVS MAC handling may rewrite in-memory NVS when fallback random MAC generation occurs. Interrupt normalization compensates for firmware RX counter bugs.

## Test/Build Signals
Build requires mac80211 API compatibility. Runtime signals include successful firmware/NVS request, chip ID validation, `firmware booted`, successful `ieee80211_register_hw()`, scans completing, TX status callbacks, RX delivery, and clean stop without stuck work.
