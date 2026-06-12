# Research: sources/linux/drivers/net/wireless/ath/ath5k/rfbuffer.h

## Purpose
This header is the ath5k RF-buffer data table. It describes RF bank packets, field locations inside those packets, and default per-mode RF-bank values for multiple Atheros 5k RF chip families.

## Important APIs/Data Structures
- `struct ath5k_ini_rfbuffer` stores one RF bank entry: bank number, control register, and mode-specific data for A/XR, B, and G.
- `struct ath5k_rfb_field` describes a bit field in the raw RF-buffer packet with length, bit position, and column shift.
- `struct ath5k_rf_reg` maps a logical RF register index to a bank and RF-buffer field.
- `enum ath5k_rf_regs_idx` provides stable logical indices for shared RF controls such as turbo mode, OB/DB bias, XPD, gain, power-down bits, voltage regulator fields, and timing fields.
- Static tables include `rf_regs_5111`, `rf_regs_5112`, `rf_regs_5112a`, `rf_regs_2413`, `rf_regs_2316`, `rf_regs_5413`, `rf_regs_2425`, and default `rfb_*` bank arrays for RF5111, RF5112, RF5112A, RF2413, RF2316, RF5413, RF2425, RF2317, and RF2417.

## Control Flow
The header has no executable flow. Runtime RF setup code includes these tables, selects the table matching the detected radio, copies default bank data for the target channel mode, then uses the logical `ath5k_rf_reg` mappings to patch fields before committing RF banks to hardware.

## Dependencies
The tables depend on register addresses and RF-bank write semantics defined outside this header, especially the `AR5K_RF_GAIN()` register family and RF buffer control registers. The data also depends on ath5k channel-mode conventions where the three-element mode arrays map to A/XR, B, and G mode values.

## Integration Points
- Used by ath5k RF register initialization and channel programming code to build the RF buffer sent to the radio.
- Provides logical RF field identifiers consumed by gain calibration, transmit-power setup, OB/DB calibration, turbo-mode selection, and chipset-specific workarounds.
- Complements `rfgain.h`, which supplies RF gain register defaults and optimization ladders.
- Closely tied to reset/channel setup because RF banks are rewritten during full hardware reset and mode changes.

## Risks
- Bit positions are raw hardware contract data; an incorrect `len`, `pos`, or `col` silently programs the wrong analog field.
- Tables differ by radio revision, and using a near-compatible table can produce subtle range, gain, or power issues rather than obvious build failures.
- Mode columns must stay consistent with callers' mode indexing.
- The RF2317/RF2417 tables intentionally duplicate mostly RF2425 data with noted TODOs, so future cleanup must preserve the small revision differences.
- Header-defined static const data can increase object size in every translation unit that includes it if inclusion is not controlled.

## Test/Build Signals
- Compile coverage catches missing macros and type mismatches but not RF correctness.
- Runtime signals are successful RF initialization, stable association, expected TX power and sensitivity, and correct operation across all supported radio revisions and bands.
- Regression testing should include channel changes, calibration, turbo/half/quarter-rate cases where supported, and devices with RF5111/RF5112/RF2413/RF2316/RF5413/RF2425-family radios.
