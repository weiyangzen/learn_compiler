# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_CfoTracking.c

## Purpose
Implements carrier frequency offset tracking by adjusting crystal capacitance and BB ATC state based on parsed per-packet CFO tails.

## Important APIs/Data Structures
Exports `ODM_CfoTrackingReset`, `ODM_CfoTrackingInit`, `ODM_CfoTracking`, and `odm_parsing_cfo`. Internal helpers set/get crystal cap and ATC status. State lives in `struct cfo_tracking` inside `struct dm_odm_t`.

## Control Flow
Packet parsing stores CFO tail values and increments a packet counter for valid station packets. The watchdog path calls `ODM_CfoTracking`; it returns if ability is disabled, resets to defaults when unlinked or not a single-entry link, ignores unchanged packet counters, converts CFO tail to kHz, filters one abnormal jump, toggles adjustment state using high/low thresholds, disables adjustment when BT is enabled, clamps crystal cap to 0..0x3f, and toggles ATC around the CFO threshold.

## Dependencies
Includes `odm_precomp.h`; uses `PHY_SetBBReg`, `PHY_QueryBBReg`, `REG_MAC_PHY_CTRL`, and ODM register macros for `BB_ATC`.

## Integration Points
`odm_HWConfig.c` calls `odm_parsing_cfo` while parsing OFDM PHY status. `ODM_DMWatchdog` invokes `ODM_CfoTracking` after RSSI/DIG/EDCA work.

## Risks
Only station IDs other than zero update CFO, so assumptions about MAC ID 0 matter. BT-enabled state forces default crystal cap. The algorithm is designed for one active entry; multi-station links reset tracking.

## Test/Build Signals
Build validates register macro visibility. Runtime signals are changing `CrystalCap` when CFO exceeds thresholds, packet counter movement after OFDM packets, and stable reset behavior on disconnect or multi-entry state.
