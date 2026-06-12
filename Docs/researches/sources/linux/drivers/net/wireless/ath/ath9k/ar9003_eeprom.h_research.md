# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_eeprom.h

## Purpose

`ar9003_eeprom.h` defines the packed AR9300/AR9003 EEPROM schema, constants, rate indexes, compression algorithm identifiers, OTP address helpers, and public EEPROM-derived helper prototypes used by the AR9003 ath9k hardware code. It is the contract between raw calibration storage, `ar9003_eeprom.c`, and other AR9003 modules that need EEPROM-derived RF, gain, antenna, PAPRD, and regulator data.

## Important APIs/Data Structures

- Size/count constants describe the exact EEPROM layout: calibration piers, target-power pier counts, CTL counts, band-edge counts, maximum chains, customer data size, future modal bytes, and total byte-addressable EEPROM size.
- `enum targetPowerHTRates`, `enum targetPowerLegacyRates`, `enum targetPowerCckRates`, and `enum ar9300_Rates` define indexes into EEPROM target-power arrays and the expanded per-rate power array written into PHY TX power registers.
- `struct eepFlags` contains operation flags and miscellaneous EEPROM flags.
- `enum CompressAlgorithm` identifies restore encodings. The C implementation uses `_CompressNone` and `_CompressBlock`; other values are reserved by the schema.
- `struct ar9300_base_eep_hdr` stores global board data such as regulatory domains, TX/RX chain masks, capability flags, RF silent GPIO state, device type, power-table offset, tuning caps, feature bits, GPIO assignments, TX/RX gain indexes, and software regulator value.
- `struct ar9300_modal_eep_header` stores band-specific RF data such as antenna switch tables, attenuation, temperature/voltage slopes, spur bins, noise-floor thresholds, quick-drop, XPA values, timing fields, antenna gain, PAPRD masks, SPDT switch control, and XLNA bias.
- `struct ar9300_cal_data_per_freq_op_loop`, `struct cal_tgt_pow_legacy`, `struct cal_tgt_pow_ht`, `struct cal_ctl_data_2g`, and `struct cal_ctl_data_5g` define calibration pier, target-power, and regulatory edge payloads.
- `struct ar9300_BaseExtension_1` and `struct ar9300_BaseExtension_2` add antenna diversity, misc feature bits, temperature slope extensions, quick-drop extensions, and 5 GHz low/high attenuation values.
- `struct ar9300_eeprom` is the top-level packed image, combining base header, 2 GHz modal/calibration/target/CTL data, 5 GHz modal/calibration/target/CTL data, and extension blocks.

## Control Flow

The header itself has no executable control flow, but it shapes multiple runtime flows. EEPROM restore code allocates or fills a `struct ar9300_eeprom`, using this layout as the byte-for-byte target of flash/EEPROM/OTP/template restoration. Channel setup code selects either `modalHeader2G` or `modalHeader5G` through helper functions and applies the fields to hardware registers. Power setup code uses the rate enums to map EEPROM target powers to the expanded `ar9300RateSize` array. Regulatory code uses CTL constants and `cal_ctl_data_*` structures to cap that power array by band edge.

OTP macros such as `AR9300_OTP_BASE(_ah)`, `AR9300_OTP_STATUS(_ah)`, and `AR9300_OTP_READ_DATA(_ah)` branch on chip revision macros to select the correct OTP register aperture before the C file polls for valid data.

## Dependencies

The header includes `<linux/types.h>` and relies on kernel integer/endian types such as `u8`, `s32`, `__le16`, and `__le32`. It refers to ath9k types declared elsewhere, including `struct ath_hw` and `struct ath9k_channel`, and to chip revision macros such as `AR_SREV_9340()` and `AR_SREV_9550()` through OTP helper macros. Several array sizes depend on broader ath9k EEPROM constants such as `AR_EEPROM_MODAL_SPURS`.

## Integration Points

- Included by `ar9003_eeprom.c`, which implements the restore, board-value, calibration, and transmit-power logic against these structures.
- Included indirectly or directly by AR9003 PHY/MAC code that calls helpers for gain indexes, antenna switch tables, PAPRD masks, PAPRD scale factors, internal regulator programming, and power-register writing.
- The public prototypes provide a narrow read API for other modules so they do not need to inspect packed EEPROM fields directly.
- The top-level `struct ar9300_eeprom` must match stored EEPROM/template data exactly because the C file copies raw bytes into this structure.

## Risks

- The structures are `__packed`; any field reordering, size change, or missing endian annotation would break compatibility with stored EEPROM images and built-in templates.
- Constants encode hardware assumptions such as pier counts, chain count, and CTL edge counts. A device variant with different storage dimensions requires coordinated changes in both header and restore/power logic.
- OTP address macros embed revision-specific register maps. If a revision predicate is incomplete, OTP reads can access the wrong address range.
- The rate enums are used as array indexes across power computation and register programming; inserting or reordering enum values would corrupt power-table mapping.
- Several reserved or future fields are present for layout stability. Reusing them without version checks could break older EEPROM images.

## Test/Build Signals

- Compile coverage should include all code that includes this header, especially `ar9003_eeprom.c` and `ar9003_hw.c`, to catch missing type declarations and enum/array-size mismatches.
- Structure-size and offset checks are useful because the packed layout is externally serialized.
- Runtime validation should compare restored EEPROM version/template version, chain masks, modal headers, and target-power arrays against known-good hardware dumps.
- Power-table tests should verify that every `enum ar9300_Rates` index maps to the intended register field in `ar9003_hw_tx_power_regwrite()`.
