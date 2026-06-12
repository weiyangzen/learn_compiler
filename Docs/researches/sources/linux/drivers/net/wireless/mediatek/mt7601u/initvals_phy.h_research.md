# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/initvals_phy.h

## Purpose
This header stores static RF and temperature/bandwidth-specific BBP register tables for MT7601U PHY initialization and calibration modes.

## Important APIs/Data Structures
It defines `RF_REG_PAIR`, arrays `rf_central`, `rf_channel`, `rf_vga`, multiple `bbp_*_temp*` tables, `struct reg_table`, `BBP_TABLE`, and `bbp_mode_table[3][3]`. The tables cover central RF blocks, channel bank settings, VGA, and BBP settings for normal/high/low temperature and 20/40 MHz modes.

## Control Flow
There is no executable control flow. PHY code selects tables based on calibration state, temperature, and bandwidth, then writes register pairs.

## Dependencies
The header depends on MT MCU RF register addressing macros and `struct mt76_reg_pair`.

## Integration Points
MT7601U PHY initialization and calibration code includes this header to program RF/BBP state during probe, channel changes, and temperature-related recalibration.

## Risks
These constants directly affect RF behavior. Wrong table selection or values can cause poor sensitivity, spurs, channel-14 issues, or 20/40 MHz misconfiguration. Comments note a suspicious BBP178 override for channel 14 OBW.

## Test/Build Signals
Runtime validation includes successful PHY init, stable association, channel switching, acceptable RSSI/noise behavior, and calibration across temperature modes.
