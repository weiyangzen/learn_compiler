# Research: sources/linux/drivers/net/wireless/mediatek/mt76/testmode.c

## Purpose
This file implements shared nl80211 testmode handling for mt76 PHYs. It parses testmode netlink attributes, manages test states, creates injected test TX frames, queues fixed-count transmissions, and dumps test parameters/statistics.

## Important APIs/Data Structures
Exports include `mt76_tm_policy`, `mt76_testmode_alloc_skb`, `mt76_testmode_set_state`, `mt76_testmode_cmd`, `mt76_testmode_dump`, and `mt76_testmode_tx_pending`. Core state lives in `struct mt76_testmode_data` under `phy->test`, with counters for pending/queued/done TX and RX statistics.

## Control Flow
Commands parse attributes, apply defaults, validate rate/power/timing values, invoke optional driver `test_ops->set_params`, and optionally transition state. Entering `TX_FRAMES` allocates a random-data SKB, validates legacy/HT/VHT rate settings, asks the driver to set state, then schedules the TX worker. `mt76_testmode_tx_pending` repeatedly clones the prepared SKB into the selected queue until count, queue, or queued-limit bounds are hit. Dumps either stats or current parameters.

## Dependencies
Dependencies include nl80211 testmode netlink policy APIs, mac80211 TX metadata, mt76 TX queue ops, random data generation, and driver-specific `test_ops`.

## Integration Points
It is called from mac80211 testmode callbacks and the mt76 TX worker. Driver test hooks provide chip-specific RF/test-state programming while shared code handles generic parameter parsing and frame generation.

## Risks
Incorrect state transitions can leave test SKBs queued or workers disabled. Rate validation differs by PHY mode and band; bad validation can create invalid descriptors. Long TX counts require proper completion wakeups to avoid stop timeouts.

## Test/Build Signals
Build depends on `CONFIG_NL80211_TESTMODE` users. Runtime signals are accepted testmode commands, visible parameter dumps, increasing TX queued/done counters, RX stats reporting, and clean transition back to idle/off.
