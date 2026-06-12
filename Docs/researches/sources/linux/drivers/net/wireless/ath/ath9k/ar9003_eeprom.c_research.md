# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_eeprom.c

## Purpose

`ar9003_eeprom.c` implements the AR9300/AR9003 EEPROM operation table for ath9k. It restores calibration data from flash, external EEPROM, OTP, or built-in templates; exposes selected EEPROM parameters through the common `eeprom_ops` interface; applies board-specific analog/RF settings; computes target transmit powers; enforces CTL/regulatory limits; writes power tables to hardware registers; and records calibration/noise-floor values for the active channel.

The file is also a large data carrier: it embeds several default `struct ar9300_eeprom` templates (`ar9300_default`, `ar9300_x113`, `ar9300_h112`, `ar9300_x112`, `ar9300_h116`) that serve as fallback or compression references when real EEPROM blocks contain only deltas.

## Important APIs/Data Structures

- `const struct eeprom_ops eep_ar9300_ops`: the integration surface consumed by the common ath9k hardware layer. It provides callbacks for EEPROM validation, restore, parameter lookup, debug dump, board-value application, ADDAC setup, transmit-power setup, spur lookup, and eepmisc access.
- `struct ar9300_eeprom`: the packed EEPROM image defined in `ar9003_eeprom.h` and stored in `ah->eeprom.ar9300_eep`. This file reads and mutates the in-memory instance, then converts fields into register programming.
- Built-in template table `ar9300_eep_templates[]`: maps template versions to static EEPROM images for compressed EEPROM delta restoration.
- `ath9k_hw_ar9300_get_eeprom()`: answers common `enum eeprom_param` queries such as MAC address words, regulatory domain, op flags, TX/RX masks, PAPRD support, chain mask reduction, antenna diversity control, and antenna gain.
- `ath9k_hw_ar9300_fill_eeprom()`: restores `ah->eeprom.ar9300_eep` from flash/EEPROM/OTP/template data.
- `ath9k_hw_ar9300_set_board_values()`: applies modal and base EEPROM settings to analog/RF registers for a channel.
- `ath9k_hw_ar9300_set_txpower()`: computes, clamps, and writes per-rate transmit power for a channel.
- Public helpers exported through the header include antenna-control getters, PAPRD mask/scale helpers, `ar9003_hw_internal_regulator_apply()`, and `ar9003_hw_tx_power_regwrite()`.

## Control Flow

EEPROM restoration starts in `ath9k_hw_ar9300_fill_eeprom()`, which passes the in-memory EEPROM object to `ar9300_eeprom_restore_internal()`. If flash is enabled, the code first tries `ar9300_eeprom_restore_flash()` and accepts the image when the TX/RX mask is not empty or all-ones. Otherwise it seeds memory with `ar9300_default`, probes several reverse-growing EEPROM base addresses, then probes OTP. Once a valid header is found, it walks compressed blocks, unpacks the four-byte header, bounds-checks length, verifies a 16-bit checksum, and calls `ar9300_compress_decision()` to either copy an uncompressed image or apply block deltas over a reference template.

Board programming flows through `ath9k_hw_ar9300_set_board_values()`. It derives the band from `struct ath9k_channel`, then applies XPA timing, XPA bias, antenna switch tables, drive strength, XLNA bias, attenuation, quick-drop, internal regulator settings, tuning caps, minimum CCA thresholds, TX-end-to-XPA-off timing, thermometer selection, and thermal ADC calibration. Many helpers branch on `AR_SREV_*` chip revision macros and on EEPROM feature bits.

Transmit-power setup starts with EEPROM target powers in `ar9003_hw_get_target_power_eeprom()`. Legacy, CCK, HT20, and optionally HT40 target arrays are produced by frequency interpolation over target-power piers. `ath9k_hw_ar9300_set_txpower()` then optionally adjusts PAPRD-targeted MCS powers, calls `ar9003_hw_set_power_per_rate_table()` to apply regulatory CTL edge limits and antenna reduction, updates `regulatory->max_power_level`, and, unless running in test mode, writes the PHY TX power registers, applies calibration, stores PAPRD target power, writes self-generated frame power, and enables or disables TPC-specific register state.

Calibration flows through `ar9003_hw_calibration_apply()`. For each chain, it finds the best lower and higher calibration piers for the current frequency, interpolates correction, temperature, voltage, and noise-floor values, calls `ar9003_hw_power_control_override()`, and stores calibrated noise floor/power values in `ah->nf_2g` or `ah->nf_5g`.

## Dependencies

This file depends on the ath9k hardware abstractions from `hw.h`, EEPROM layout declarations from `ar9003_eeprom.h`, register macros from the AR9003 PHY/MAC headers included through `hw.h`, and MCI helpers such as `ath9k_hw_mci_is_enabled()` and `ar9003_mci_get_max_txpower()`. It uses kernel helpers and idioms including `kzalloc()`, `kfree()`, `memcpy()`, `memset()`, `get_unaligned_be16()`, `get_unaligned_le16()`, `le16_to_cpu()`, `le32_to_cpu()`, `BIT()`, `min()`, and `abs()`.

Register access is entirely through ath9k macros such as `REG_READ`, `REG_WRITE`, `REG_RMW`, `REG_RMW_FIELD`, `REG_SET_BIT`, and `REG_CLR_BIT`. EEPROM/OTP storage access uses `ath9k_hw_nvram_read()`, `ath9k_hw_use_flash()`, and `ath9k_hw_wait()`.

## Integration Points

- `eep_ar9300_ops` is the primary integration point with generic ath9k attach/reset/channel code.
- `ath9k_hw_ar9300_set_board_values()` is expected to run during channel/reset setup after EEPROM data has been restored and before the radio is used.
- `ath9k_hw_ar9300_set_txpower()` connects EEPROM target powers, regulatory CTL limits, PAPRD, TPC, and calibration into the PHY programming sequence.
- `ar9003_hw_get_tx_gain_idx()` and `ar9003_hw_get_rx_gain_idx()` are consumed by `ar9003_hw.c` to select INI gain tables.
- Antenna and PAPRD getters are consumed by other AR9003 modules that need modal EEPROM values without knowing the full layout.
- Debug dump helpers are compiled only under ath9k debugfs options and integrate EEPROM visibility into diagnostics.

## Risks

- EEPROM restore walks storage backward from chip-specific base addresses; off-by-one or bad bound checks could select invalid data or skip valid calibration blocks.
- `ar9300_compress_decision()` does not propagate `ar9300_uncompress_block()` failure to its caller in the block-compression case, so a bad delta can leave a partially restored template while the outer loop continues.
- `ath9k_hw_ar9300_check_eeprom()` always returns success, so real integrity validation is concentrated in restore checks and may not catch all malformed in-memory images.
- Register programming is highly revision-specific. A wrong `AR_SREV_*` branch can program the wrong PMU, switch-table, attenuation, or XPA fields.
- Regulatory power limiting depends on CTL edge tables, channel centers, and band-specific mode lists. Incorrect CTL matching can over-limit performance or under-limit transmit power.
- Several comments mark incomplete or uncertain behavior, including ADDAC being empty, spur channel returning `AR_NO_SPUR`, and hard-coded HT40 PDADC increment.

## Test/Build Signals

- Build coverage should include `ath9k` with AR9003 support and both debugfs-enabled and debugfs-disabled configurations because `ath9k_hw_ar9003_dump_eeprom()` has conditional implementations.
- Runtime signals include EEPROM restore debug logs (`EEPROM`), regulatory power logs (`REGULATORY`), and calibration logs for per-chain correction/noise-floor values.
- Hardware smoke tests should exercise EEPROM-backed and OTP-backed devices, 2 GHz and 5 GHz channels, HT20 and HT40, multiple chain masks, PAPRD enabled/disabled, TPC enabled/disabled, and representative revisions such as AR9330, AR9485, AR9462, AR9550, AR9565, and AR9580.
- Static validation should watch packed-structure size assumptions, endian conversions, array bounds for pier/rate/chain loops, and register-field usage under each chip revision branch.
