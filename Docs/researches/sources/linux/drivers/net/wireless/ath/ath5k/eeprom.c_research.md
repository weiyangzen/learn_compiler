# Research: sources/linux/drivers/net/wireless/ath/ath5k/eeprom.c

## Purpose

`eeprom.c` parses ath5k EEPROM/NVRAM contents into `ah->ah_capabilities.cap_eeprom`. It validates headers and checksums, extracts capability and RFKill metadata, reads per-mode RF settings, decodes power calibration data for multiple EEPROM/RF formats, reads target-rate power and regulatory CTL data, supplies spur channel information, and frees dynamically allocated calibration curves on detach.

## Important APIs/Data Structures

- `ath5k_eeprom_init()` is the main parser entry point. It runs header, mode, power-calibration, CTL, and spur parsers.
- `ath5k_eeprom_detach()` frees allocated per-pier `pd_curves`.
- `ath5k_eeprom_mode_from_channel()` maps channel hardware mode values to EEPROM mode indices.
- Header/mode parsing is handled by `ath5k_eeprom_init_header()`, `ath5k_eeprom_init_modes()`, `ath5k_eeprom_read_ants()`, and `ath5k_eeprom_read_modes()`.
- Frequency conversion and pier setup use `ath5k_eeprom_bin2freq()`, `ath5k_eeprom_read_freq_list()`, `ath5k_eeprom_init_11a_pcal_freq()`, and `ath5k_eeprom_init_11bg_2413()`.
- Power calibration has three readers/converters: `*_5111`, `*_5112`, and `*_2413`, all converting into generic `struct ath5k_pdgain_info` arrays referenced by `struct ath5k_chan_pcal_info`.
- `ath5k_eeprom_read_target_rate_pwr_info()`, `ath5k_eeprom_read_ctl_info()`, and `ath5k_eeprom_read_spur_chans()` fill rate power, regulatory edge power, and spur mitigation tables.
- It relies heavily on `struct ath5k_eeprom_info` fields defined in `eeprom.h`.

## Control Flow

Initialization starts with `ath5k_eeprom_init_header()`, which reads magic/protection/regdomain/version/header, optionally computes a checksum over default or custom EEPROM length, reads newer miscellaneous words, handles legacy 2 GHz OB/DB fields, detects HB63, extracts RFKill pin/polarity, and detects whether PCIe SERDES programming is expected.

`ath5k_eeprom_init_modes()` walks 11a, 11b, and 11g offsets. For each mode it reads antenna switch settings, RF timing values, noise thresholds, OB/DB, XPD/X gain settings, false-detect thresholds, I/Q calibration, margin/turbo values, and, for certain versions, initial calibration pier frequencies.

Power calibration is selected by EEPROM version and EEMAP. Older/default layouts use RF5111 PCDAC curves. EEMAP 1 uses RF5112 XPD curves, with one or two gain curves. EEMAP 2 on v5+ uses RF2413 PDDAC curves with variable section offsets based on supported modes and PD gain counts. Each reader decodes tightly packed EEPROM words, then conversion functions allocate normalized `pd_curves` with `pd_step` and quarter-dBm `pd_pwr` arrays and set per-pier min/max power.

After channel calibration, the parser reads target-rate power tables for every mode, then CTL regulatory edge tables and spur channels. Detach loops over modes and frees all allocated PD curve arrays for supported modes.

## Dependencies

- Includes `<linux/slab.h>`, `ath5k.h`, `reg.h`, and `debug.h`.
- Uses EEPROM layout macros, sizes, enums, and structures from `eeprom.h`.
- Low-level reads go through `ath5k_hw_nvram_read()` via `AR5K_EEPROM_READ()`.
- Uses kernel allocation helpers `kcalloc()`, `kzalloc_objs()`, and `kfree()`.
- Depends on chip fields such as `ah_ee_version`, `ah_mac_version`, `ah_radio`, and parsed capability storage under `ah_capabilities`.

## Integration Points

- Attach/reset setup calls `ath5k_eeprom_init()` before PHY power calibration and regulatory setup consume the parsed data.
- PCI/AHB bus code provides the concrete NVRAM read operation.
- PHY code consumes `ee_pwr_cal_*`, `ee_rate_tpwr_*`, `ee_pd_gains`, `ee_pdc_to_idx`, noise thresholds, antenna control tables, spur channels, and mode-specific RF timing values.
- RFKill setup consumes `ee_rfkill_pin` and `ee_rfkill_pol`.
- Regulatory code consumes `ee_regdomain`, `ee_ctl[]`, and `ee_ctl_pwr[]`.

## Risks

- EEPROM parsing is version- and bit-layout-sensitive; a single offset or shift error corrupts downstream calibration.
- Dynamic allocation occurs per calibration pier and PD curve; partial allocation failures rely on `ath5k_eeprom_free_pcal_info()` cleanup.
- `ath5k_eeprom_read_pcal_info_5112()` rejects zero or more-than-two PD gains, while 2413 accepts more curves; unsupported masks can fail attach.
- Custom EEPROM size handling bounds the checksum loop but still trusts a broad maximum.
- Some legacy behavior is encoded as compatibility overrides for old versions, so refactors must preserve historical defaults.

## Test/Build Signals

- Compile coverage should catch structure field and macro drift between `eeprom.c` and `eeprom.h`.
- Attach logs report invalid custom EEPROM size and invalid checksum failures.
- Runtime validation should confirm successful parsing across old v3 layouts, v4 EEMAP 1 layouts, v5 EEMAP 2 layouts, and devices missing individual A/B/G modes.
- Memory-error testing should exercise allocation failure cleanup in all three power-calibration converters.
- RF performance tests should validate txpower tables, noise floor behavior, spur mitigation, and regulatory CTL limits after parsing.
