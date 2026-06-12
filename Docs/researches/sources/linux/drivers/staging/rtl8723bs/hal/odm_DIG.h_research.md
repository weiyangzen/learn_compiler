# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_DIG.h

## Purpose
Declares DIG, false-alarm, adaptivity, and CCK packet-detection state and APIs.

## Important APIs/Data Structures
Defines `struct dig_t` for current/previous IGI, thresholds, backoff, CCK CCA threshold, forbidden IGI, media state, and antenna-diversity RSSI. Defines `struct false_ALARM_STATISTICS` for OFDM/CCK failure and CCA counters. Declares all DIG/NHM/adaptivity/false-alarm APIs implemented in `odm_DIG.c` and constants such as `DM_DIG_MIN_NIC`, `DM_DIG_FA_TH*`, and LPS false-alarm thresholds.

## Control Flow
No executable flow is present. The fields define the state machine used by `odm_DIG.c`: init, abort checks, false-alarm-based IGI adjustment, forbidden IGI recovery, and CCK threshold updates.

## Dependencies
Relies on ODM include context for bool and integer types plus bit macros.

## Integration Points
Included by `odm.h` and `odm_precomp.h`; `struct dig_t` and `struct false_ALARM_STATISTICS` are embedded in `struct dm_odm_t`.

## Risks
Threshold constants are central tuning inputs; accidental changes can alter receive sensitivity or false-alarm behavior. Several fields are legacy or unused in this subset, which can obscure which state is live.

## Test/Build Signals
Compile success validates declarations. Runtime coverage should focus on transitions of `CurIGValue`, `rx_gain_range_min/max`, and false-alarm counters.
