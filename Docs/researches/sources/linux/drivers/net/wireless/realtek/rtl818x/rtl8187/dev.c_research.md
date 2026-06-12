# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/rtl8187/dev.c

## Purpose
This is the main RTL8187/RTL8187B USB mac80211 driver. It handles USB device matching, EEPROM parsing, hardware start/stop, URB-based TX/RX, mac80211 operations, RF-kill integration, optional LED setup, and module registration.

## Important APIs/Data Structures
Key structures are `rtl8187_table`, `rtl818x_rates`, `rtl818x_channels`, TX/RX descriptor structs from `rtl8187.h`, `struct rtl8187_priv`, and `rtl8187_ops`. Major callbacks include `rtl8187_probe()`, `rtl8187_disconnect()`, `rtl8187_start()`, `rtl8187_stop()`, `rtl8187_tx()`, `rtl8187_rx_cb()`, `rtl8187_config()`, `rtl8187_bss_info_changed()`, `rtl8187_conf_tx()`, and EEPROM bitbang helpers.

## Control Flow
Probe allocates `ieee80211_hw`, initializes private state, reads EEPROM width/MAC/TX power data, detects RTL8187 versus RTL8187B revisions, selects RF ops with `rtl8187_detect_rf()`, registers the hw, then initializes LEDs and RF-kill. Start locks `conf_mutex`, runs either legacy or 8187B hardware init, initializes RX URBs, sets RX/TX configuration, and enables MAC paths. TX prepends the correct hardware descriptor, chooses a USB endpoint, submits a bulk URB, and completes status either immediately, through RTL8187B status URBs, or through delayed retry-count work. RX callbacks parse the trailing hardware header, populate `ieee80211_rx_status`, pass frames to mac80211, and resubmit URBs. Config temporarily enables MAC loopback before RF channel changes.

## Dependencies
The file depends on Linux USB, EEPROM 93cx6, mac80211, `rtl8187.h`, `rtl8225.h`, `rfkill.h`, and optionally `leds.h`. It uses the register access functions implemented in `rtl8225.c`.

## Integration Points
mac80211 enters through `rtl8187_ops`; USB enters through `rtl8187_driver`. RF operations come from `rtl8225.c`; RF-kill polling from `rfkill.c`; LED registration from `leds.c`; shared registers from `rtl818x.h`.

## Risks
The driver uses many raw USB register addresses and magic values. TX status handling differs sharply by chip revision and can misattribute retries. RX signal scaling is heuristic. Channel changes depend on loopback to avoid hardware lockups. Probe has complex EEPROM layout differences for RTL8187B and early misidentified devices.

## Test/Build Signals
Build success requires all four module objects and mac80211/USB APIs. Runtime logs include chip name, ASIC revision, RF name, rfkill mask, invalid MAC fallback, reset timeouts, and status warnings. Hardware validation should cover probe, start/stop, association, TX status, RX reporting, channel changes, RF-kill, and disconnect.
