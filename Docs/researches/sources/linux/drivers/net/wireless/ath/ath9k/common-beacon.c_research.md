# Research: sources/linux/drivers/net/wireless/ath/ath9k/common-beacon.c

## Purpose
`common-beacon.c` provides shared ath9k/ath9k_htc beacon timer calculations for station, IBSS, and AP-style modes. It translates `struct ath_beacon_config` into hardware timer intervals and station beacon-miss state.

## Important APIs/Data Structures
- Exported APIs are `ath9k_cmn_beacon_config_sta()`, `ath9k_cmn_beacon_config_adhoc()`, and `ath9k_cmn_beacon_config_ap()`.
- `ath9k_get_next_tbtt()` computes the next target beacon transmit time from current TSF, beacon response fudge, and interval.
- `struct ath_beacon_config` carries input interval/DTIM/bmiss and output `nexttbtt`/`intval`.
- `struct ath9k_beacon_state` is filled for station hardware beacon timers.

## Control Flow
- Station config returns `-EPERM` when no primary STA VIF is associated, then computes TBTT, DTIM, BMISS threshold, sleep duration, and TSF-out-of-range threshold.
- IBSS config converts interval to microseconds, chooses creator or joined-IBSS next TBTT behavior, and toggles SWBA interrupt mask based on enable state.
- AP config divides the beacon interval by beacon buffer count for staggered slots, computes next TBTT, and toggles SWBA interrupt mask.

## Dependencies
- Depends on `common.h`, ath9k hardware TSF helpers, interrupt masks, TU/usec conversion macros, and common op flags.
- Exported for use by full ath9k and common HTC/shared paths.

## Integration Points
- `beacon.c` wraps these helpers to actually disable interrupts, program hardware timers, and set station timers.
- Shared beacon calculations keep AP/IBSS/STA behavior consistent across ath9k driver variants.

## Risks
- Incorrect TU/usec conversion or `FUDGE` timing can shift beacon timers and cause missed beacons.
- Station BMISS threshold is clamped to hardware-supported range; bad input bmiss timeout changes roaming/disconnect sensitivity.
- AP staggered interval depends on caller passing correct beacon-buffer count.

## Test/Build Signals
- Compile signal is exported symbol use by ath9k/ath9k_htc.
- Runtime signals include SWBA/BMISS interrupts, correct STA sleep timing, AP multi-BSS beacon staggering, and debug category `BEACON`.
