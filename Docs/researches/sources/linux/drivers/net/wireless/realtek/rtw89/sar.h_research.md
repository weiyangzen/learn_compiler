# Research: sources/linux/drivers/net/wireless/realtek/rtw89/sar.h

## Purpose
This header exposes the SAR and TAS interface used by the rest of the rtw89 driver. It defines the query parameter shape, the per-source handler abstraction, public SAR capability, and lifecycle/tracking entry points.

## Important APIs/Data Structures
`RTW89_SAR_TXPWR_MAC_MAX` and `RTW89_SAR_TXPWR_MAC_MIN` define the final MAC-power clamp range. `struct rtw89_sar_parm` carries the channel center frequency, number of transmit chains, and optional forced RF path. `struct rtw89_sar_handler` describes a source and supplies the callback used by `sar.c`. Public declarations include `rtw89_sar_capa`, `rtw89_query_sar()`, `rtw89_print_sar()`, `rtw89_print_tas()`, `rtw89_ops_set_sar_specs()`, TAS lifecycle callbacks, `rtw89_sar_init()`, and `rtw89_sar_track()`.

## Control Flow
The header itself has no executable flow, but it defines the contract: initialization establishes SAR/TAS state, cfg80211 set-SAR calls update common SAR specs, chip TX power code queries `rtw89_query_sar()`, and periodic tracking calls `rtw89_sar_track()` to re-evaluate dynamic ACPI/TAS state.

## Dependencies
The header includes `core.h`, so all exported types assume the full rtw89 core model, including `struct rtw89_dev`, RF path enums, and `enum rtw89_ntx`. It also references cfg80211/mac80211 SAR and HW types.

## Integration Points
The header is consumed by chip power code, mac80211 operation registration, debug paths, scan/channel context code, firmware timer control, and driver initialization. `rtw89_sar_capa` is the advertised cfg80211 capability for user-space SAR control.

## Risks
Because `struct rtw89_sar_parm` expresses both general and forced-path queries, callers must set `force_path` consistently with `path`; otherwise path-specific ACPI SAR behavior can be skipped. The exported min/max are signed `s8`-sized limits in MAC units, so callers must not reinterpret them as dBm without conversion.

## Test/Build Signals
Build coverage comes from any rtw89 object including `sar.h`. Useful runtime signals include successful registration of SAR capability, valid SAR query results under the wiphy lock, and no unresolved references for TAS callbacks when feature-specific code is enabled.
