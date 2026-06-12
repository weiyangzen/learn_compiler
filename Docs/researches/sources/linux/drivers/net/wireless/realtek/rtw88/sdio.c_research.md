# Research: sources/linux/drivers/net/wireless/realtek/rtw88/sdio.c

## Purpose
This file implements the rtw88 SDIO HCI transport: register read/write access, direct vs indirect addressing, TX queueing and page-budget checks, RX FIFO draining, SDIO interrupt handling, power-save hooks, probe/remove/shutdown, and the `rtw_hci_ops` table for SDIO devices.

## Important APIs/Data Structures
- `rtw_sdio_ops` provides `tx_write`, `tx_kick_off`, setup/start/stop, deep/link power-save hooks, register accessors, reserved-page writes, and H2C writes.
- `rtw_sdio_probe()`, `rtw_sdio_remove()`, `rtw_sdio_shutdown()`, and exported `rtw_sdio_pm_ops` are the module-facing lifecycle APIs used by chip SDIO glue.
- `struct rtw_sdio` stores the `sdio_func`, IRQ mask, RX address counter, SDIO 3.0 mode, IRQ thread marker, TX workqueue data, and per-hardware-queue SKB queues.
- `struct rtw_sdio_tx_data` stores the TX report sequence number in mac80211 SKB driver data.

## Control Flow
Probe allocates `ieee80211_hw`, initializes `rtw_dev`, installs SDIO HCI ops/type, initializes core state, claims/enables the SDIO function, sets block size, initializes IRQ mask and TX queues, sets chip info, claims the SDIO IRQ, and registers hardware. Register access chooses direct IO for SDIO local/bus addresses or non-SDIO3 cases, otherwise uses indirect config/data registers with polling. TX flow prepares descriptors with alignment padding, queues SKBs by hardware queue, and a single-thread workqueue drains queues from high to low priority after checking free TX pages. RX interrupt flow reads HISR, drains RX request lengths up to a bounded total, parses each aggregated descriptor with `rtw_rx_query_rx_desc()`, dispatches C2H or mac80211 RX, and clears interrupt status.

## Dependencies
The file depends on Linux MMC/SDIO APIs, mac80211 allocation/status APIs, rtw88 core/mac/fw/ps/reg/rx/tx helpers, chip page size and WCPU generation, firmware feature `FW_FEATURE_TX_WAKE`, and SDIO register constants from `sdio.h`.

## Integration Points
Chip-specific SDIO modules call `rtw_sdio_probe/remove/shutdown`. Common rtw88 core calls the HCI ops for register IO, firmware/reserved-page writes, TX submission, start/stop, and power-save transitions. RX integrates with `rx.c`; TX status integrates with `tx.c` report tracking.

## Risks
Register addressing has multiple domains and indirect fallbacks; wrong direct/indirect selection can fail under power-off or SDIO3 conditions. TX backpressure depends on free-page accounting and requeues on `-EBUSY`; persistent page read errors can stall queues. RX FIFO draining intentionally continues after read errors to keep device buffers aligned. IRQ context is tracked to avoid recursive SDIO host claiming. Alignment padding modifies descriptor offsets and must stay consistent with firmware expectations.

## Test/Build Signals
Signals include successful SDIO probe and block-size setup, IRQ claim and RX interrupts, stable TX under page pressure, C2H handling, RX aggregation parsing, suspend setting `MMC_PM_KEEP_POWER`, and clean remove without leaked IRQ/workqueue/SKB state.
