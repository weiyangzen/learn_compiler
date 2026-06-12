# Research: sources/linux/drivers/net/wireless/realtek/rtw88/sar.h

## Purpose
This header declares the rtw88 SAR interface and defines the common cfg80211 SAR unit conversion factor used by `sar.c`.

## Important APIs/Data Structures
- `RTW_COMMON_SAR_FCT` documents cfg80211 `NL80211_SAR_TYPE_POWER` units as 1/4 dBm and represents the factor as 2.
- `struct rtw_sar_arg` identifies one SAR lookup by SAR band, RF path, and rate section.
- `rtw_sar_capa` is the exported cfg80211 SAR capability descriptor.
- `rtw_query_sar()` and `rtw_set_sar_specs()` are the public functions for querying and applying SAR.

## Control Flow
There is no runtime flow in the header. It provides the argument contract for SAR conversion and later TX power lookup.

## Dependencies
The header includes `main.h` for rtw88 core types and depends on cfg80211 SAR types such as `struct cfg80211_sar_capa` and `struct cfg80211_sar_specs`.

## Integration Points
Driver registration code can expose `rtw_sar_capa` to wireless core, while regulatory/SAR callbacks call `rtw_set_sar_specs()`. PHY/TX power code passes `struct rtw_sar_arg` to `rtw_query_sar()`.

## Risks
All array indexing safety depends on callers providing valid `sar_band`, `path`, and `rs` values. The conversion factor must stay aligned with cfg80211 units; a mismatch would produce systematic power-limit errors.

## Test/Build Signals
Build signals are prototype consistency with `sar.c`. Runtime signals include cfg80211 accepting the capability ranges and TX power calculations observing applied SAR values.
