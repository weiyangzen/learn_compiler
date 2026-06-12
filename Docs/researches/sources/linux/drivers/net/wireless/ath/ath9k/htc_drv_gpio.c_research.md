# Research: sources/linux/drivers/net/wireless/ath/ath9k/htc_drv_gpio.c

## Purpose

`htc_drv_gpio.c` implements HTC-specific Bluetooth coexistence work scheduling, LED control, and rfkill polling. It mirrors parts of non-HTC GPIO support but uses delayed work and HTC power-save/update paths suitable for USB firmware-driven devices.

## Important APIs/Data Structures

- BTCOEX helpers include `ath_detect_bt_priority`, `ath_btcoex_period_work`, `ath_btcoex_duty_cycle_work`, init/resume/cancel work helpers, `ath9k_htc_start_btcoex`, `ath9k_htc_stop_btcoex`, and `ath9k_htc_init_btcoex`.
- `ATH_HTC_BTCOEX_PRODUCT_ID` identifies products that should enable 3-wire coexistence.
- LED functions are `ath9k_init_leds`, `ath9k_configure_leds`, `ath9k_led_brightness`, `ath9k_led_work`, and `ath9k_deinit_leds`.
- Rfkill functions are `ath9k_start_rfkill_poll`, `ath9k_htc_rfkill_poll_state`, and `ath_is_rfkill_set`.

## Control Flow

BT coexistence initialization first respects global `btcoex_enabled`, detects the product string, configures 3-wire GPIOs and hardware, initializes delayed work, and ties coexistence hardware to the BE queue. Starting coexistence sets weights, enables hardware, and schedules the period work immediately. Period work samples BT priority, updates target coexistence capability through HTC, selects stomp mode, enables coexistence, and schedules a duty-cycle work item plus the next period. Duty-cycle work relaxes or lowers stomp mode for the WLAN slice. LED initialization chooses a hardware-specific GPIO, requests output, registers a LED classdev, and defers actual GPIO writes to workqueue context. Rfkill polling wakes the device, reads GPIO/polarity, restores power, and reports to wiphy.

## Dependencies

The file depends on `htc.h`, ath9k hardware GPIO/BTCOEX helpers, HTC target capability update, mac80211 delayed work and LED APIs, rfkill polling APIs, jiffies/time helpers, and HTC power-save wake/restore functions.

## Integration Points

HTC probe/init calls the BTCOEX and LED setup hooks declared in `htc.h`. mac80211 LED callbacks enter `ath9k_led_brightness`; rfkill polling enters `ath9k_htc_rfkill_poll_state`; stop/disconnect paths call deinit/stop helpers to cancel delayed work and free GPIOs.

## Risks

The LED brightness field is duplicated in `htc.h` for this config, which can block builds before this file compiles. BTCOEX delayed work must be canceled synchronously before hardware teardown to avoid use-after-free. Product-string matching enables 3-wire coexistence by prefix and may miss or overmatch devices. LED GPIO writes are active-low and do not currently honor an active-high config in this HTC path.

## Test/Build Signals

Build should cover `CONFIG_ATH9K_BTCOEX_SUPPORT` and `CONFIG_MAC80211_LEDS`. Runtime signals include delayed BTCOEX work scheduling/canceling, target capability updates succeeding, BT scan/priority bits changing with GPIO activity, LED class device registration and GPIO toggling, rfkill state changes, and no workqueue callbacks after disconnect.
