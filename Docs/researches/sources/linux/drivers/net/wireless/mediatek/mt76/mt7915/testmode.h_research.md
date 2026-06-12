# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/testmode.h

## Purpose
This header defines packed MCU payloads and enums used by mt7915 testmode. It is the ABI bridge between `testmode.c` and firmware ATE/RF_TEST commands.

## Important APIs/data structures
`struct mt7915_tm_cmd` is the main ATE command envelope, carrying `testmode_en`, `param_idx`, and a union for TRX, frequency offset, slot timing, clean TX queue, raw data, or opaque test payload. `struct mt7915_tm_rf_test` is the RF_TEST command envelope with operation mode, frequency, function index, calibration dump, or continuous TX payload. `struct tm_tx_cont` describes continuous TX channel, bandwidth, antenna, rate, band, and TX descriptor mode fields.

Enums define MAC TRX modes (`TM_MAC_TX`, `TM_MAC_RX`, TXRX/RXV combinations), RF operation modes (`RF_OPER_NORMAL`, `RF_OPER_RF_TEST`, ICAP, spectrum), and TAM arbitration operation values.

## Control flow
The header has no executable flow. `testmode.c` populates these packed structures, converts multi-byte fields to little-endian, and submits them through mt76 MCU message helpers.

## Dependencies
It depends on kernel integer types, endian types, and the firmware command IDs used by mt7915 MCU code. The layout must match firmware expectations exactly, so `__packed` is part of the interface contract.

## Integration points
`mt7915_tm_set_freq_offset()`, `mt7915_tm_set_trx()`, `mt7915_tm_clean_hwq()`, `mt7915_tm_set_slot_time()`, `mt7915_tm_set_tx_cont()`, and `mt7915_tm_rf_switch_mode()` all use these structures. The TAM enum is consumed by MURU arbitration control in testmode.

## Risks
Any field-size, padding, endian, or enum-value change can break firmware communication. The `test[72]` and RF parameter padding fields are intentionally opaque capacity reserves and should not be repurposed without checking firmware ABI. Boolean fields in packed command structs must match firmware interpretation.

## Test/build signals
Compile-time coverage comes from `testmode.c`. Runtime signals are successful ATE command acknowledgements, correct TX/RX/continuous TX behavior, and no firmware errors when toggling RF operation modes.
