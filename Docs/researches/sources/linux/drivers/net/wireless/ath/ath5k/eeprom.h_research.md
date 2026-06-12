# Research: sources/linux/drivers/net/wireless/ath/ath5k/eeprom.h

## Purpose

`eeprom.h` defines the ath5k EEPROM layout contract and the in-memory calibration structures populated by `eeprom.c`. It maps raw EEPROM word offsets, version-dependent fields, capability bits, calibration table sizes, regulatory CTL encodings, spur channel encodings, and per-radio calibration formats into constants and C structs usable by reset, PHY, regulatory, and power-control code.

## Important APIs/Data Structures

- Offset and version macros such as `AR5K_EEPROM_MAGIC`, `AR5K_EEPROM_VERSION_*`, `AR5K_EEPROM_INFO()`, `AR5K_EEPROM_MODES_11A()`, `AR5K_EEPROM_CTL()`, and `AR5K_EEPROM_GROUPS_START()` encode the EEPROM address map.
- Header extraction macros such as `AR5K_EEPROM_HDR_11A()`, `AR5K_EEPROM_HDR_RFKILL()`, `AR5K_EEPROM_EEMAP()`, `AR5K_EEPROM_TARGET_PWRSTART()`, and capability disable macros describe device features.
- `AR5K_EEPROM_READ()` and `AR5K_EEPROM_READ_HDR()` wrap `ath5k_hw_nvram_read()` and return `-EIO` on read failure; they assume an `ah` variable in scope.
- `enum ath5k_eeprom_freq_bands`, `enum ath5k_ant_table`, `enum ath5k_ctl_mode`, and `enum ath5k_powertable_type` name bands, antenna tables, regulatory modes, and power table styles.
- `struct ath5k_chan_pcal_info_rf5111`, `struct ath5k_chan_pcal_info_rf5112`, and `struct ath5k_chan_pcal_info_rf2413` model raw radio-family-specific power calibration.
- `struct ath5k_pdgain_info`, `struct ath5k_chan_pcal_info`, `struct ath5k_rate_pcal_info`, and `struct ath5k_edge_power` are generic forms used after parsing.
- `struct ath5k_eeprom_info` is the main parsed EEPROM cache inside `ah->ah_capabilities.cap_eeprom`.

## Control Flow

This header does not execute control flow directly, but its macros drive parser branching. EEPROM version constants decide which offsets are used through `AR5K_EEPROM_OFF()`. Header bits decide whether 11a, 11b, and 11g sections are supported. EEMAP values select the power calibration format in `eeprom.c`. Fixed array-size constants bound loops over modes, piers, power points, CTL edges, spur channels, and PD gain curves.

The data structures establish a two-stage parsing model: raw family-specific calibration values are first read into the `rf5111_info`, `rf5112_info`, or `rf2413_info` union in `struct ath5k_chan_pcal_info`; conversion code then fills `pd_curves`, `min_pwr`, and `max_pwr` for radio-independent interpolation.

## Dependencies

- The macros expect ath5k register helper macros such as `AR5K_REG_MS()` and type definitions such as `u8`, `u16`, `s8`, `s16`, and `bool`.
- `AR5K_EEPROM_READ()` depends on `ath5k_hw_nvram_read()` and an `ah` pointer in the caller scope.
- The parsed structures are embedded under `struct ath5k_capabilities` in `ath5k.h`.
- Regulatory and PHY code depend on CTL, target-power, spur, antenna, and power-calibration fields defined here.

## Integration Points

- `eeprom.c` is the primary consumer and fills `struct ath5k_eeprom_info`.
- PHY/power code consumes `ee_pwr_cal_*`, `ee_rate_tpwr_*`, `ee_pd_gains`, `ee_pdc_to_idx`, noise-floor thresholds, antenna control words, and spur channels.
- RFKill and GPIO setup use `ee_rfkill_pin` and `ee_rfkill_pol`.
- PCI/AHB bus code provides the low-level EEPROM read operation that the header macro wraps.
- Regulatory setup uses `ee_regdomain`, `ee_ctl[]`, and `ee_ctl_pwr[]`.

## Risks

- Version-dependent offsets are tightly packed and easy to misuse; an incorrect version comparison can shift all later reads.
- `AR5K_EEPROM_VERSION_4_7` is defined as `0x3007` with a comment questioning `4007`, which is a compatibility hazard.
- `AR5K_EEPROM_READ()` is a control-flow macro that returns from the caller; use outside functions returning `int` would be unsafe.
- Many arrays have fixed hardware-derived sizes; parser loops must respect these limits exactly.
- Calibration units vary by field: half dBm, quarter dBm, 0.1 dB, raw PCDAC/PDDAC, and fbin encodings are all present.

## Test/Build Signals

- Build failures here usually surface as missing constants or struct fields across EEPROM, PHY, regulatory, and RFKill code.
- Parser tests or hardware boot logs should confirm EEPROM checksum, mode support, calibration pier counts, CTL edge conversion, and spur table defaults.
- Static review should verify loops in `eeprom.c` stay within the array sizes defined here.
- Hardware validation should cover old EEPROM versions, v4 EEMAP 1, v5 EEMAP 2, RFKill-enabled devices, and devices without all A/B/G modes.
