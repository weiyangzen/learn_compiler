# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/sdio_mac.c

## Purpose
This file implements MT7921 SDIO MAC reset and bus recovery support. It owns the SDIO interrupt enable/disable helpers, wfsys reset sequencing, initial reset, runtime MAC reset, and a host-card reset fallback when SDIO register access fails.

## Important APIs and Data Structures
- `mt7921s_wfsys_reset(struct mt792x_dev *dev)` toggles SDIO `MCR_WHCR` reset bits, waits for `WF_RST_DONE`, and reacquires driver/firmware ownership around the reset.
- `mt7921s_init_reset(struct mt792x_dev *dev)` performs the early reset path by stopping SDIO workers, purging MCU responses, resetting wfsys, and re-enabling interrupts.
- `mt7921s_mac_reset(struct mt792x_dev *dev)` is the full recovery path used after runtime faults; it restarts firmware, EEPROM setup, MAC init, and `__mt7921_start`.
- `mt7921s_host_reset(struct mt792x_dev *dev)` and `mt7921s_card_reset()` detect/read SDIO bus failure and schedule a card-level MMC host remove/add cycle.
- `struct mt76_sdio`, `struct mt792x_dev`, `struct mt76_dev`, and state bits such as `MT76_MCU_RESET` and `MT76_STATE_MCU_RUNNING` are the main state carriers.

## Control Flow
Normal reset flow first drains software state: pending TX SKBs are freed, TX queues are scheduled, MCU waiters are woken, response queues are purged, and SDIO workers are stopped. IRQs are then disabled, `mt7921s_wfsys_reset()` asserts/deasserts hardware reset bits and confirms reset completion, workers and IRQs are restored, and firmware/MAC startup is replayed.

The host-reset branch probes `MCR_WHCR` under SDIO host ownership. On error it marks `bus_hung`, stores the SDIO object in a file-global pointer, and schedules `sdio_reset_work`, which releases the SDIO IRQ, removes the MMC host, waits briefly, and re-adds it.

## Dependencies
The file depends on Linux SDIO/MMC APIs, `readx_poll_timeout`, mt76 SDIO helpers, MT7921 MCU PM-control helpers, and shared connac MAC reset helpers. It includes `mt7921.h`, `../mt76_connac2_mac.h`, and `../sdio.h`.

## Integration Points
The exported reset routines are selected by the MT7921 SDIO HIF layer and are expected to pair with `sdio_mcu.c` ownership transitions. The full reset path integrates with firmware loading (`mt7921_run_firmware`), EEPROM programming, `mt7921_mac_init`, and mac80211 start through `__mt7921_start`.

## Risks
- The file-global `msdio` assumes one active SDIO reset context and would be fragile if multiple devices reset concurrently.
- Reset sequencing is timing-sensitive; `msleep`, `usleep_range`, and poll timeouts must match hardware behavior.
- If `bus_hung` is set, parts of reset intentionally return success to let card re-enumeration handle recovery, so callers must not assume firmware was restored.
- Worker disable/enable ordering is critical to avoid SDIO transactions during reset.

## Test and Build Signals
Build coverage comes from compiling the MT7921 SDIO driver with its SDIO and mt76 dependencies. Runtime signals include successful firmware reload after `mt7921s_mac_reset`, no stuck `MT76_MCU_RESET`, SDIO IRQs restored, and card re-enumeration after forced SDIO access failure.
