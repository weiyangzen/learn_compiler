# Research: sources/linux/drivers/net/wireless/ath/ath9k/common-beacon.h

## Purpose
`common-beacon.h` declares the shared beacon configuration helpers used to program station, IBSS, and AP beacon timing.

## Important APIs/Data Structures
- Forward declares `struct ath_beacon_config`.
- Declares `ath9k_cmn_beacon_config_sta()`, `ath9k_cmn_beacon_config_adhoc()`, and `ath9k_cmn_beacon_config_ap()`.
- The station API fills `struct ath9k_beacon_state`; AP config accepts a beacon buffer count for interval staggering.

## Control Flow
- No executable control flow exists in this header; it is an API boundary for common beacon timer setup.

## Dependencies
- Relies on `struct ath_hw` and `struct ath9k_beacon_state` being visible through including contexts.
- Implemented in `common-beacon.c` and included from `common.h`.

## Integration Points
- Used by `beacon.c` to combine shared timer math with ath9k-specific interrupt and tasklet handling.
- Allows common ath9k code to reuse beacon timing logic across driver variants.

## Risks
- Prototype changes affect all beacon configuration callers.
- Caller must supply valid `ath_beacon_config` contents and correct AP beacon-buffer count.

## Test/Build Signals
- Header validation is compile-time through common ath9k builds.
- Runtime signals are the same as `common-beacon.c`: beacon timer correctness and SWBA/BMISS behavior.
