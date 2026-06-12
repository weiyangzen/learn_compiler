# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar5008_initvals.h

## Purpose

This header provides static AR5008/AR5416 initialization tables for ath9k hardware programming. The arrays contain register address/value sequences for mode-specific, common, RF gain, Bank6 TPC, and ADDAC setup used by AR5416-class hardware during initialization.

## Important APIs/Data Structures

- `ar5416Modes[][5]` maps register addresses to values for four operating modes: 5 GHz HT20, 5 GHz HT40, 2 GHz HT40, and 2 GHz HT20.
- `ar5416Common[][2]` maps register addresses to mode-independent values.
- `ar5416BB_RfGain[][3]` maps baseband/RF gain registers to 5 GHz and 2 GHz values.
- `ar5416Bank6TPC[][3]` maps Bank6 transmit-power-control programming entries to 5 GHz and 2 GHz values.
- `ar5416Addac[][2]` maps ADDAC programming entries to common values.

## Control Flow

This header has no executable control flow. It is included by ath9k hardware initialization code, which wraps these arrays with `INIT_INI_ARRAY()` and later iterates them to write register values appropriate for the selected chip, band, and channel mode. The array column layout is the key contract: consumers select the address column and the value column matching the operating mode or band.

## Dependencies

The header depends on `u32` being defined before inclusion. It is consumed by AR9002/AR5008 hardware initialization code in the same ath9k directory. The values are meaningful only with the register map and INI-array helpers defined elsewhere in ath9k hardware code.

## Integration Points

The tables are referenced by AR9002 hardware setup for AR5416-family devices. Search results show `ar9002_hw.c` includes this file and initializes `ah->iniModes`, `ah->iniCommon`, `ah->iniAddac`, `ah->iniBB_RfGain`, and `ah->iniBank6` from these arrays for the base AR5416 path. These tables therefore feed the shared hardware reset and channel setup flow.

## Risks

- Table values are hardware calibration/programming constants. Any accidental edit can break RF initialization, regulatory behavior, sensitivity, or transmit power.
- Column ordering must match the consumer's mode selection logic. Reordering columns or changing dimensions without updating consumers would program wrong registers.
- Duplicate register addresses in Bank6 and ADDAC tables are intentional sequencing data; deduplicating them would change hardware programming behavior.
- Because this is a header of `static const` arrays, inclusion assumptions matter. It should stay included only where the static definitions are needed to avoid unnecessary object growth.

## Test/Build Signals

Build signals include successful inclusion by AR9002 hardware code and correct `INIT_INI_ARRAY()` dimensions. Runtime signals include successful AR5416/AR5008 device initialization, register programming without hardware attach failures, valid channel mode transitions across 2 GHz/5 GHz and HT20/HT40, stable calibration, and no regressions in RF gain or transmit-power behavior.
