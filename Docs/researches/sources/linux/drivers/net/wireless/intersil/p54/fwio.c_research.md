# Research: sources/linux/drivers/net/wireless/intersil/p54/fwio.c

## Purpose
This file implements p54 firmware parsing and firmware control-frame construction. It discovers firmware capabilities and sends LMAC control messages for EEPROM readback, MAC setup, scan/channel changes, LEDs, EDCA, power save, key upload, statistics, multicast filters, beacon TIM updates, TX cancel, and station unlock.

## Important APIs/data structures
Public APIs include `p54_parse_firmware()`, `p54_download_eeprom()`, `p54_update_beacon_tim()`, `p54_sta_unlock()`, `p54_tx_cancel()`, `p54_setup_mac()`, `p54_scan()`, `p54_set_leds()`, `p54_set_edcf()`, `p54_set_ps()`, `p54_init_xbow_synth()`, `p54_upload_key()`, `p54_fetch_statistics()`, and `p54_set_groupfilter()`. The local allocator `p54_alloc_skb()` creates firmware control SKBs with `struct p54_hdr`.

Control payloads are defined in `lmac.h`, including `struct p54_setup_mac`, `struct p54_scan_head`, scan body variants, `struct p54_led`, `struct p54_edcf`, `struct p54_psm`, `struct p54_keycache`, `struct p54_statistics`, and multicast/TIM/cancel structures.

## Control flow
`p54_parse_firmware()` scans boot records, validates firmware interface type, extracts version/description records, initializes RX memory limits, privacy capabilities, QoS queue limits, firmware version text, and RX keycache bitmap. Runtime helpers allocate a control SKB, fill the appropriate payload, and submit it through `p54_tx()`.

`p54_download_eeprom()` serializes EEPROM readback through `eeprom_mutex`, stores the target buffer in `priv->eeprom`, sends a version-dependent EEPROM request, and waits for completion. `p54_setup_mac()` selects station/AP/IBSS/monitor/hibernate filter mode from mac80211 state. `p54_scan()` composes a channel-change scan command from EEPROM-derived IQ, power, curve, rate, and RSSI calibration data. `p54_upload_key()` maps mac80211 cipher choices into firmware keycache entries.

## Dependencies
The file depends on p54 common state, firmware boot-record definitions in `p54.h`, LMAC wire structures in `lmac.h`, EEPROM definitions, mac80211 types, firmware loader data, SKB allocation, completions, and kernel allocation/export helpers.

## Integration points
Bus drivers call `p54_parse_firmware()` before upload/registration. EEPROM parsing calls `p54_download_eeprom()` for devices that read calibration through firmware. `main.c` calls setup, scan, EDCA, power-save, key, stats, group-filter, TIM, and station-unlock helpers in response to mac80211 operations. LED support calls `p54_set_leds()`.

## Risks
Firmware control payload sizes and version-dependent layouts must match LMAC expectations. `p54_alloc_skb()` rejects large control frames and high pending depth, so callers must handle allocation failures. EEPROM download uses shared `priv->eeprom` state and completions, making mutex coverage important. Scan command construction assumes matching calibration entries for the current frequency; missing data aborts channel changes.

## Test/build signals
Build signals are successful `p54common` linkage and exported symbols for front ends. Runtime signals include firmware interface/version logs, obsolete firmware warnings, cryptographic accelerator capability logs, EEPROM readback completion, channel-change success/failure, and correct mac80211 reactions to setup/scan/key/stat commands.
