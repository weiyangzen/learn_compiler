# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/testmode.c

## Purpose
This file implements mt7915 cfg80211/mt76 testmode operations for factory/RF testing. It translates mt76 testmode state and netlink parameters into MCU ATE/RF_TEST commands, hardware register adjustments, packet generation, RX statistics, and cleanup when leaving testmode.

## Important APIs/data structures
The public object is `const struct mt76_testmode_ops mt7915_testmode_ops`, with `.set_state`, `.set_params`, and `.dump_stats`. Internal command helpers include `mt7915_tm_set_tx_power()`, `mt7915_tm_set_freq_offset()`, `mt7915_tm_mode_ctrl()`, `mt7915_tm_set_trx()`, `mt7915_tm_clean_hwq()`, `mt7915_tm_set_slot_time()`, `mt7915_tm_set_tam_arb()`, `mt7915_tm_set_ipg_params()`, `mt7915_tm_set_tx_len()`, `mt7915_tm_set_tx_cont()`, and `mt7915_tm_rf_switch_mode()`.

`tm_change_map` maps changed mt76 testmode attributes to local update bits. `struct reg_band` and `reg_backup_list` define the per-band hardware registers saved/restored around testmode. The command payload structs are defined in `testmode.h`.

## Control flow
Entering or leaving testmode goes through `mt7915_tm_set_state()`. It updates `mphy->test.state`, then dispatches to TX frame, RX frame, continuous TX, or general init/teardown handlers depending on old and new states. `mt7915_tm_init()` enables firmware test mode, backs up/restores registers, toggles TRX state, creates or tears down monitor BSS/STA state, and resets TAM arbitration on exit. TX frame mode updates channel, computes SPE index, configures TAM arbitration, derives IPG/duty-cycle timing, allocates a generated skb for time-limited TX, and enables MAC TX. RX mode clears counters and enables RX/RXV. Continuous TX switches firmware RF_TEST mode, builds channel/rate/antenna payload, and returns to normal mode when stopped.

## Dependencies
The file depends on mt7915 core types, MAC/MCU helpers, testmode netlink state in `struct mt76_testmode_data`, cfg80211 rate calculation, mac80211 channel definitions, and mt76 register accessors. It sends `MCU_EXT_CMD(ATE_CTRL)`, `MCU_EXT_CMD(TX_POWER_FEATURE_CTRL)`, and `MCU_EXT_CMD(RF_TEST)` messages.

## Integration points
The operations are installed into mt76 testmode handling for mt7915 PHYs. They interact with monitor VIF setup, EDCA updates, MURU/TAM controls, channel programming, tx skb allocation, and per-band MIB counters. Register backup/restore protects normal AGG/TMAC/RFCR settings from testmode changes.

## Risks
Testmode directly changes timing, RX filters, aggregation protection, and firmware RF operation mode; failure to restore state can affect normal traffic. The register backup pointer is allocated lazily and per PHY, so allocation failure silently skips backup. Antenna-mask validation happens only in set-params, while some state transitions depend on preexisting valid test data. Continuous TX command packing is sensitive to rate-mode/channel-width translations.

## Test/build signals
Build coverage requires `CONFIG_NL80211_TESTMODE` and mt7915. Runtime validation should exercise transitions among OFF, IDLE, TX_FRAMES, RX_FRAMES, and TX_CONT; verify netlink stats contain RCPI/RSSI/SNR/FCS data; and confirm normal AP/STA operation after leaving testmode. Factory tests should cover both bands and mt7915/mt7916 rate modes.
