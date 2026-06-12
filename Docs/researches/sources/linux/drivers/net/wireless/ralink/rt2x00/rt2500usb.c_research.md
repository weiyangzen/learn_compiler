# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2500usb.c

## Purpose

`rt2500usb.c` is the device-specific rt2x00 USB driver for Ralink RT2570 hardware. It binds USB IDs to `rt2x00usb_probe()`, implements RT2570 register/BBP/RF access, validates EEPROM contents, initializes hardware, configures runtime radio/mac80211 settings, formats TX/RX descriptors, manages beacon URBs, and registers the driver callbacks consumed by rt2x00lib and mac80211.

The module exposes a `nohwcrypt` parameter that disables hardware encryption support.

## Important APIs and Data Structures

- Register accessors:
  - `rt2500usb_register_read()`, `rt2500usb_register_write()`, and `rt2500usb_register_multiwrite()` wrap rt2x00 USB vendor requests for 16-bit CSR access.
  - `_lock` variants use `rt2x00usb_vendor_req_buff_lock()` when `csr_mutex` is already held.
  - `rt2500usb_regbusy_read()` polls indirect-access busy bits with `REGISTER_USB_BUSY_COUNT` and `REGISTER_BUSY_DELAY`.
- Indirect PHY access:
  - `rt2500usb_bbp_read()` and `rt2500usb_bbp_write()` use `PHY_CSR7`/`PHY_CSR8`.
  - `rt2500usb_rf_write()` uses `PHY_CSR9`/`PHY_CSR10` and caches the written value with `rt2x00_rf_write()`.
- Configuration callbacks:
  - `rt2500usb_config_key()`, `rt2500usb_config_filter()`, `rt2500usb_config_intf()`, `rt2500usb_config_erp()`, `rt2500usb_config_ant()`, `rt2500usb_config_channel()`, `rt2500usb_config_txpower()`, `rt2500usb_config_ps()`, and `rt2500usb_config()` implement rt2x00lib/mac80211 configuration.
- Device lifecycle:
  - `rt2500usb_init_registers()`, `rt2500usb_wait_bbp_ready()`, `rt2500usb_init_bbp()`, `rt2500usb_enable_radio()`, `rt2500usb_disable_radio()`, `rt2500usb_set_state()`, and `rt2500usb_set_device_state()` bring hardware up/down and move BBP/RF between power states.
- TX/RX:
  - `rt2500usb_write_tx_desc()` fills the five-word USB TX descriptor defined in `rt2500usb.h`.
  - `rt2500usb_write_beacon()` builds a beacon skb with descriptor, prepares a real beacon URB plus a one-byte guardian URB, and toggles beacon generation.
  - `rt2500usb_get_tx_data_len()` enforces USB transfer length quirks.
  - `rt2500usb_fill_rxdone()` copies the trailing RX descriptor, decodes status/signal/cipher fields, and trims the skb.
- Probe and registration:
  - `rt2500usb_validate_eeprom()`, `rt2500usb_init_eeprom()`, and `rt2500usb_probe_hw_mode()` produce device identity, capabilities, channels, TX power defaults, LEDs, rfkill, and RSSI offset.
  - `rt2500usb_mac80211_ops`, `rt2500usb_rt2x00_ops`, `rt2500usb_ops`, `rt2500usb_device_table`, and `rt2500usb_driver` connect this implementation to mac80211, rt2x00lib, rt2x00usb, and the USB core.

## Control Flow

Probe starts through the USB driver's `.probe`, which delegates to `rt2x00usb_probe()` with `rt2500usb_ops`. rt2x00lib then calls `probe_hw`: EEPROM is read from USB, missing/invalid words are patched with defaults, the MAC address is registered, RT2570/RF type is validated, LED and rfkill capabilities are derived, channel tables are selected by RF chip, and rt2x00 capability flags are set.

Radio enable calls `rt2500usb_enable_radio()`, which initializes MAC/PHY registers, resets the device, configures BBP ID registers, disables beaconing, wakes the device, marks host ready, configures LNA/PHY defaults, frame size, crypto defaults, low RF latch, and automatic sequence generation. BBP initialization waits for BBP register 0 to become valid, writes a fixed baseline table, and applies optional EEPROM BBP overrides.

Runtime mac80211 changes enter through rt2x00lib callbacks. Channel/power changes write RF channel values and `RF3_TXPOWER`; filter changes update `TXRX_CSR2`; interface changes update beacon preload, TSF sync, MAC, and BSSID; ERP changes update preamble, basic rates, beacon interval, and slot/SIFS/EIFS; antenna changes update BBP R2/R14 and PHY CCK/OFDM antenna/flip fields; power-save changes program autowake before asking the device to sleep or wake.

TX frames are prepared by writing descriptor words into skb headroom and marking `SKBDESC_DESC_IN_SKB`. Beacons take a special path: beacon generation is disabled, descriptor space is pushed, debugfs can dump the beacon, a guardian byte URB is submitted first, the real beacon URB follows from the completion callback, and `TXRX_CSR19` is toggled several times to stabilize beacon generation.

RX completion decodes the descriptor appended at the end of the USB transfer. It copies the descriptor to stable skb metadata, maps CRC/PHY/cipher errors to rt2x00/mac80211 flags, computes dBm RSSI using `rssi_offset`, records signal format, sets BSS flags, and trims the skb to the reported data length.

## Dependencies

- Linux USB, module, delay, slab, kernel, and ethernet headers.
- rt2x00 core APIs from `rt2x00.h` and USB transport APIs from `rt2x00usb.h`.
- Hardware register, descriptor, EEPROM, RF, and BBP definitions from `rt2500usb.h`.
- mac80211 APIs and constants: `ieee80211_ops`, `ieee80211_hw_set()`, key flags, filter flags, channel context emulation, BSS change flags, and power-save configuration.
- Optional integration with `CONFIG_RT2X00_LIB_DEBUGFS` and `CONFIG_RT2X00_LIB_LEDS`.
- USB core structures and URB helpers: `struct usb_driver`, `struct usb_device_id`, `usb_fill_bulk_urb()`, `usb_submit_urb()`, and bulk pipe helpers.

## Integration Points

- USB device table binds many vendor/product IDs to this module.
- `rt2500usb_ops` advertises module name, EEPROM/RF sizes, TX queue count, queue initialization, mac80211 ops, rt2x00lib ops, and optional debugfs.
- mac80211 routes TX, start/stop, interface, config, key, scan, stats, BSS, queue, rfkill, antenna, ringparam, and flush operations through generic rt2x00mac helpers, which then call the device-specific rt2x00lib hooks where needed.
- rt2x00usb supplies initialization, uninitialization, queue kicking/flushing, watchdog, suspend/resume/disconnect, EEPROM reads, and vendor requests.
- Hardware crypto integrates with rt2x00lib and mac80211 by setting `CAPABILITY_HW_CRYPTO`, `REQUIRE_COPY_IV`, `IEEE80211_KEY_FLAG_GENERATE_IV`, and `IEEE80211_KEY_FLAG_GENERATE_MMIC`.
- Debugfs exposes CSR, EEPROM, BBP, and RF spaces through `rt2500usb_rt2x00debug`.

## Risks

- Indirect BBP/RF access is serialized by `csr_mutex` and busy-bit polling. Missing a lock variant or failing to observe busy bits can corrupt PHY programming.
- Hardware crypto has strong limitations: WEP keys only work reliably at index 0, all hardware keys must use the same cipher, pairwise/shared key slots can collide, and IV/MMIC generation is split between hardware expectations and mac80211.
- `rt2500usb_write_beacon()` depends on guardian URB ordering and repeated `TXRX_CSR19` toggles. Changes here can break beacon transmission or leak/drop beacon skbs.
- USB TX length must be even but not a multiple of endpoint maxpacket; violating this quirk can stall or truncate transfers.
- RX descriptor is at the transfer tail and must be copied before rt2x00usb moves frame data. Incorrect ordering can parse invalid status.
- `rt2500usb_config_ant()` uses `BUG_ON()` for software diversity inputs, so callers must normalize antenna selection first.
- EEPROM validation mutates in-memory EEPROM defaults. Bad defaults affect RF type, antenna, RSSI, tuning, and hardware capability exposure.
- The probe path resets `rssi_offset` to `DEFAULT_RSSI_OFFSET` after EEPROM initialization, so changes to calibration handling need care.

## Test and Build Signals

- Build the `rt2500usb` module with USB, mac80211, rt2x00, optional LED, and optional debugfs configurations.
- Probe logs should show a valid RT2570 and one of RF2522/RF2523/RF2524/RF2525/RF2525E/RF5222; invalid chipset errors indicate EEPROM/register interpretation failure.
- Radio-on smoke tests should pass register initialization and BBP readiness without "BBP register access failed" or "Indirect register access failed" errors.
- TX/RX tests should cover normal data, ACK status, RSSI/signal decoding, CRC/PLCP failure reporting, and USB maxpacket boundary lengths.
- Beacon/AP or IBSS tests should exercise the guardian URB path and repeated beacon generation toggles.
- Key tests should cover nohwcrypt, WEP index fallback, mixed-cipher rejection, TKIP/CCMP behavior, and software crypto fallback.
- Power-save/rfkill/LED tests should exercise GPIO0 rfkill polling, `MAC_CSR17` state transitions, autowake programming, and LED period/link/activity registers.
