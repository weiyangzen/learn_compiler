# Research: sources/linux/drivers/net/wireless/ath/carl9170/eeprom.h

## Purpose

`eeprom.h` defines the packed EEPROM layout for AR9170/CARL9170 devices. The driver reads this data from device EEPROM and uses it for supported bands, MAC address, regulatory domain, RF modal parameters, calibration piers, target power tables, CTL edge limits, and LED mode information.

## Important APIs and data structures

- `AR9170_EEPROM_START` is the hardware offset used by `main.c` when reading EEPROM words.
- `struct ar9170_eeprom_modal` stores per-band analog/RF modal parameters: antenna controls, gain, attenuation, IQ calibration, settling times, spur channels, and power-chain adjustments.
- `struct ar9170_calibration_data_per_freq` stores per-frequency PD gain calibration points.
- `struct ar9170_calibration_target_power_legacy` and `struct ar9170_calibration_target_power_ht` store target powers for legacy and HT rates.
- `struct ar9170_calctl_edges` and `struct ar9170_calctl_data` model conformance test limit edge data.
- `struct ar9170_eeprom` is the full packed EEPROM image consumed by the driver.
- LED constants such as `AR9170_LED_MODE_POWER_ON`, `AR9170_LED_MODE_CONN_STATE_*`, and `struct ar9170_led_mode` describe EEPROM LED policy fields.

## Control flow

This header defines layout only. Runtime flow starts in `main.c`, where `carl9170_read_eeprom()` reads the full `struct ar9170_eeprom` from `AR9170_EEPROM_START`; `carl9170_parse_eeprom()` validates basic fields and configures bands, streams, regulatory data, and permanent MAC address. Later, `phy.c` reads modal headers, calibration piers, target-power tables, and CTL edge data during channel setup and power calibration.

## Dependencies

- Uses Linux fixed-width endian types such as `__le16` and `__le32`; callers must convert fields with `le16_to_cpu()` and `le32_to_cpu()`.
- Assumes the device EEPROM byte layout matches the packed C structs exactly.
- Constants such as `AR5416_MAX_CHAINS`, `AR5416_NUM_CTLS`, and target-power counts are shared with the PHY calibration code.

## Integration points

- `struct ar9170` embeds `struct ar9170_eeprom`.
- `main.c` uses top-level fields including `length`, `operating_flags`, `reg_domain`, `mac_address`, `rx_mask`, and `tx_mask`.
- `phy.c` uses `modal_header`, `cal_freq_pier_*`, `cal_pier_data_*`, `cal_tgt_pwr_*`, `ctl_index`, and `ctl_data`.
- `mac.c` uses `tx_mask` and calibrated power arrays derived from EEPROM to program transmit power control.

## Risks

- Packed layout and endian handling are critical. Treating little-endian fields as native values would corrupt register programming or regulatory decisions.
- EEPROM data can be absent or invalid. `main.c` checks for `length == 0xffff` and missing band flags, but many calibration arrays are trusted later by `phy.c`.
- Calibration tables use sentinel values such as `0xff`; missing or malformed sentinel placement can drive interpolation to invalid adjacent entries.
- Regulatory and power-control behavior depends on EEPROM CTL data matching the hardware and region.

## Test and build signals

- Build-time `BUILD_BUG_ON()` checks in EEPROM readers verify word alignment and transfer divisibility.
- Registration should fail cleanly with `-ENODATA`, `-EINVAL`, or `-ENOMEM` if EEPROM is missing, supports no bands, or allocation fails.
- Runtime signals include correct wiphy permanent MAC address, enabled 2.4/5 GHz band lists, valid HT stream parameters, and successful channel changes across calibrated bands.
