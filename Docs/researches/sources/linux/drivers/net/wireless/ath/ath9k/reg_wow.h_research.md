# Research: sources/linux/drivers/net/wireless/ath/ath9k/reg_wow.h

## Purpose
`reg_wow.h` defines ath9k Wake-on-Wireless register offsets and bitfields. It is the hardware map used to program wake patterns, keep-alive behavior, beacon-miss wake, magic packet wake, and WoW event status/clearing.

## Important APIs/Data Structures
- The file is a set of WoW-specific macros, not runtime code.
- `AR_WOW_PATTERN`, `AR_WOW_COUNT`, `AR_WOW_BCN_EN`, `AR_WOW_BCN_TIMO`, `AR_WOW_KEEP_ALIVE*`, and `AR_WOW_PATTERN_MATCH` define the main control/status registers.
- `AR_WOW_LENGTH1` through `AR_WOW_LENGTH4` encode pattern lengths in packed byte fields for up to 16 patterns.
- `AR_SW_WOW_CONTROL` and bits such as `AR_SW_WOW_ENABLE`, `AR_SWITCH_TO_REFCLK`, `AR_RESET_CONTROL`, and `AR_HW_WOW_DISABLE` define software WoW control behavior.
- Wake enable/status macros include `AR_WOW_MAGIC_EN`, `AR_WOW_PATTERN_EN(x)`, `AR_WOW_PATTERN_FOUND(x)`, `AR_WOW_MAGIC_PAT_FOUND`, `AR_WOW_KEEP_ALIVE_FAIL`, and `AR_WOW_BEACON_FAIL`.
- Pattern table macros include `AR_WOW_TB_PATTERN(i)`, `AR_WOW_TB_MASK(i)`, `AR_WOW_PATTERN_SUPPORTED_LEGACY`, and `AR_WOW_PATTERN_SUPPORTED`.

## Control Flow
There is no C flow. Hardware flow is implied: write pattern bytes and masks, set packed pattern lengths, enable selected pattern/magic/beacon/keep-alive triggers, enter WoW, later read status and clear event bits.

## Dependencies
- Consumers use ath9k register access helpers and the higher-level WoW hardware routines.
- The companion runtime file `wow.c` maps cfg80211 wake triggers to hardware behavior, while low-level WoW hardware code uses these register constants.

## Integration Points
- Suspend/resume paths use this register contract to program user patterns, default disconnect/deauth patterns, and wake source status.
- PCI power management uses WoW state in combination with `reg.h` PMCTRL bits.
- cfg80211 WoW capabilities are translated to these hardware pattern and status fields through ath9k WoW helper functions.

## Risks
- Packed length macros must match hardware layout. An incorrect shift/mask can associate a valid pattern with the wrong length.
- Legacy hardware supports fewer patterns than newer hardware, so callers must use the correct supported-pattern mask.
- Wake event clearing macros must preserve enable bits correctly or resume may leave stale wake events or disable required wake sources.

## Test/Build Signals
- Build coverage should include `CONFIG_PM`/WoW-capable ath9k paths that include the header.
- Runtime validation includes suspend with magic packet, user pattern, and disconnect triggers; resume should report the expected status bits.
- Pattern-length and mask programming are best validated on both legacy 8-pattern and newer 16-pattern devices.
