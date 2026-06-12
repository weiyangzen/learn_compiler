# Research: sources/linux/drivers/net/wireless/ath/ath9k/gpio.c

## Purpose

`gpio.c` implements non-HTC ath9k GPIO-adjacent features: LED registration/control, rfkill polling, and Bluetooth coexistence support for legacy 2-wire/3-wire and MCI-capable devices. It coordinates GPIO reads/writes with power management, timers, BT priority detection, WLAN/BT duty cycling, coexistence interrupt handling, and debug dump formatting.

## Important APIs/Data Structures

- LED functions are `ath_init_leds`, `ath_deinit_leds`, `ath_fill_led_pin`, and `ath_led_brightness`.
- Rfkill functions are `ath_start_rfkill_poll`, `ath9k_rfkill_poll_state`, and `ath_is_rfkill_set`.
- BT coexistence state lives in `sc->btcoex`, with timers `period_timer` and `no_stomp_timer`, `btcoex_lock`, priority counters, MCI profile state, and stomp/duty-cycle fields.
- Public BTCOEX hooks include `ath9k_init_btcoex`, `ath9k_start_btcoex`, `ath9k_stop_btcoex`, pause/resume/stop timer helpers, `ath9k_btcoex_aggr_limit`, `ath9k_btcoex_handle_interrupt`, `ath9k_deinit_btcoex`, and `ath9k_dump_btcoex`.

## Control Flow

LED initialization chooses a pin by hardware revision, requests it as output, registers a mac80211 LED class device, and toggles GPIO based on active-high configuration. Rfkill polling wakes the device, samples the configured GPIO/polarity, restores power, and reports hardware state to wiphy. BT coexistence initialization selects the scheme, sets timers or MCI state, and configures hardware. The period timer detects BT priority or MCI state, selects a stomp mode, enables coexistence, schedules a no-stomp window, and re-arms itself. Stop/pause paths delete timers and disable hardware coexistence.

## Dependencies

This file depends on `ath9k.h`, mac80211 LED/rfkill APIs, kernel timers/spinlocks/jiffies, ath9k power-save helpers, hardware GPIO and BTCOEX operations, MCI helpers, and debug formatting macros for BTCOEX dumps.

## Integration Points

Main ath9k initialization and teardown call the LED, rfkill, and BTCOEX entry points. Interrupt handling calls `ath9k_btcoex_handle_interrupt` for `ATH9K_INT_MCI`. TX aggregation can be limited through `ath9k_btcoex_aggr_limit`. Debugfs or diagnostic code can call `ath9k_dump_btcoex`.

## Risks

This source snapshot contains a duplicated `struct ath_btcoex *btcoex` declaration in `ath_btcoex_no_stomp_timer`, which is a compile risk. Timer callbacks must coordinate carefully with power-save state and spinlocks. BT priority thresholds can misclassify scan versus priority traffic, affecting throughput. MCI and legacy schemes have different assumptions, so scheme checks must stay consistent across start/stop/init.

## Test/Build Signals

Build should cover `CONFIG_MAC80211_LEDS` and `CONFIG_ATH9K_BTCOEX_SUPPORT` both enabled and disabled. Runtime signals include registered LED names, correct rfkill state transitions, BTCOEX debug dumps, period/no-stomp timer activity, aggregation limit changes under BT priority, and MCI interrupt handling without timer leaks during suspend/remove.
