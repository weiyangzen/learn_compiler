# Research: sources/linux/drivers/net/wireless/ath/ath9k/eeprom.c

## Purpose

`eeprom.c` provides common EEPROM/NVRAM utilities shared by ath9k EEPROM format implementations. It handles raw NVRAM reads from nvmem, firmware blobs, or bus EEPROM callbacks; endianness detection and checksum validation; interpolation of calibration/target-power data; regulatory power scaling; PDADC table synthesis; and selection of the correct `eeprom_ops` backend.

## Important APIs/Data Structures

- `ath9k_hw_nvram_read` multiplexes reads across `ah->nvmem_blob`, `ah->eeprom_blob`, and `common->bus_ops->eeprom_read`.
- `ath9k_hw_nvram_swap_data`, `ath9k_hw_nvram_validate_checksum`, and `ath9k_hw_nvram_check_version` are the common validation pipeline.
- `ath9k_hw_get_lower_upper_index` and `ath9k_hw_interpolate` are reusable calibration interpolation helpers.
- `ath9k_hw_get_legacy_target_powers`, `ath9k_hw_get_target_powers`, and `ath9k_hw_get_max_edge_power` derive channel-specific target and regulatory edge powers.
- `ath9k_hw_get_scaled_power` and `ath9k_hw_update_regulatory_maxpower` adjust for active TX chain count.
- `ath9k_hw_get_gain_boundaries_pdadcs` builds PD gain boundaries and a 128-entry PDADC table for default, 4K, and AR9287 calibration layouts.
- `ath9k_hw_eeprom_init` selects `eep_ar9300_ops`, `eep_ar9287_ops`, `eep_4k_ops`, or `eep_def_ops`.

## Control Flow

Initialization enters `ath9k_hw_eeprom_init`, chooses operations by silicon revision, calls `fill_eeprom`, then `check_eeprom`. Backend check functions call the common swap/checksum/version helpers before board-specific register programming. Power setup flows through target-power interpolation, CTL edge limiting, chain-based scaling, and PDADC table construction before variant files write registers.

## Dependencies

This file depends on `hw.h` for `struct ath_hw`, register access macros, channel helpers, silicon-revision predicates, regulatory state, and bus ops. It relies on EEPROM layouts and constants declared in `eeprom.h`, firmware/nvmem storage attached to `ath_hw`, and common debug logging.

## Integration Points

Every non-AR9300 EEPROM backend in this group calls these helpers. USB EEPROM reads use `ath9k_hw_usb_gen_fill_eeprom`; PCI/AHB paths generally read through bus callbacks unless external blobs are present. Regulatory and channel setup paths consume the target-power and PDADC outputs when programming hardware transmit power.

## Risks

The PDADC generator uses static temporary arrays, so concurrent use on the same compiled driver path would need external serialization. Endianness handling depends on both the magic word and `EEP_MISC`; incorrect flags can lead to double-swapped or unswapped calibration fields. Interpolation assumes sorted, non-empty pier/channel arrays. The fill helper trusts backend-provided size/start offsets.

## Test/Build Signals

Useful build signals are successful compilation of all EEPROM backends and no sparse/endian warnings around forced swaps. Runtime signals include valid EEPROM magic/version/checksum logs, correct MAC/regdomain reads, sane `regulatory->max_power_level`, and stable TX power programming across 2GHz/5GHz and HT20/HT40 channels.
