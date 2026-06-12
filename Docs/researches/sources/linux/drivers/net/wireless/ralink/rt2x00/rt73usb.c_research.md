# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt73usb.c

## Purpose
This file implements the Ralink RT73 USB wireless driver for rt2571W/rt2671 devices. It binds USB device IDs to rt2x00/mac80211 operations, manages firmware loading, EEPROM validation, hardware initialization, register access, queue behavior, crypto tables, channel/power configuration, receive status decoding, and beacon handling.

## Important APIs/Data Structures
- Module parameter `nohwcrypt` disables hardware encryption.
- Low-level accessors: `rt73usb_bbp_read/write()`, `rt73usb_rf_write()`, and rt2x00 USB register helpers.
- Configuration hooks: `rt73usb_config_shared_key()`, `rt73usb_config_pairwise_key()`, `rt73usb_config_filter()`, `rt73usb_config_intf()`, `rt73usb_config_erp()`, `rt73usb_config_ant()`, and `rt73usb_config()`.
- Firmware hooks: `rt73usb_get_firmware_name()`, `rt73usb_check_firmware()`, and `rt73usb_load_firmware()`.
- Runtime hooks: `rt73usb_start_queue()`, `rt73usb_stop_queue()`, `rt73usb_write_tx_desc()`, `rt73usb_write_beacon()`, `rt73usb_fill_rxdone()`.
- Operation tables: `rt73usb_mac80211_ops`, `rt73usb_rt2x00_ops`, `rt73usb_ops`, `rt73usb_driver`, and the USB ID table.

## Control Flow
Probe enters through `rt73usb_probe()`, which delegates to `rt2x00usb_probe()` with `rt73usb_ops`. rt2x00 then calls hardware probe routines to validate EEPROM, identify RT/RF chip types, populate supported channels/rates, and set capabilities. Firmware loading checks for a 2048-byte `rt73.bin` image with ITU-T CRC, writes it to `FIRMWARE_IMAGE_BASE`, and switches the USB device mode to firmware execution.

When the radio turns on, `rt73usb_enable_radio()` initializes MAC/PHY/security/beacon registers and BBP defaults, including EEPROM BBP overrides. mac80211 configuration changes flow through rt2x00 into channel, antenna, retry, ERP, power-save, and filter helpers. TX path code writes rt73-specific descriptors and beacon memory. RX completion copies descriptors out of skb data, maps cipher/RSSI/signal/status fields, strips the descriptor, and trims the frame.

## Dependencies
This file depends on Linux USB, mac80211, LED, CRC, delay, and ethernet helpers plus the rt2x00 core and USB layers (`rt2x00.h`, `rt2x00usb.h`) and local hardware definitions in `rt73usb.h`.

## Integration Points
- mac80211 integration is exposed through `ieee80211_ops` callbacks for TX queue configuration and TSF reads, while most device-specific work is routed through `rt2x00lib_ops`.
- USB integration is through `module_usb_driver()` and vendor/register requests.
- Firmware integration uses `MODULE_FIRMWARE(FIRMWARE_RT2571)`.
- Debugfs and LED support are conditional on `CONFIG_RT2X00_LIB_DEBUGFS` and `CONFIG_RT2X00_LIB_LEDS`.
- Hardware crypto integrates with mac80211 key flags by requesting software IV generation while storing keys in device tables.

## Risks
- BBP/RF indirect access relies on busy-bit polling and mutex discipline; missing locked variants can race CSR access.
- Key index allocation is done from hardware valid-bit registers and is sensitive to BSS index and table capacity.
- Firmware length and CRC checks are strict; incompatible firmware fails before device init.
- Beacon writes temporarily disable beacon generation and mutate skb data, so error paths must restore state and clear ownership correctly.
- RSSI and antenna tuning contain chipset/RF-specific constants that are difficult to validate without hardware.

## Test/Build Signals
- Build with `CONFIG_RT73USB`, `CONFIG_RT2X00_LIB_USB`, and optional LED/debugfs configs.
- Runtime signals include USB device probe, `rt73.bin` request success, BBP readiness, successful radio-on state, scan/association, TX/RX traffic, beaconing in AP/IBSS modes, rfkill polling, and crypto behavior with and without `nohwcrypt`.
