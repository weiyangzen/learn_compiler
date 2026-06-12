# Research: sources/linux/drivers/net/wireless/realtek/rtw89/sar.c

## Purpose
This file implements Realtek rtw89 SAR handling and TAS tracking. SAR limits are sourced either from cfg80211 user-space SAR specs or from ACPI tables, then converted into the MAC transmit-power unit consumed by chip power programming. TAS adds a dynamic adjustment layer over SAR based on recent transmit power and transmit-ratio history.

## Important APIs/Data Structures
The public APIs are `rtw89_query_sar()`, `rtw89_print_sar()`, `rtw89_print_tas()`, `rtw89_ops_set_sar_specs()`, `rtw89_tas_reset()`, `rtw89_tas_scan()`, `rtw89_tas_chanctx_cb()`, `rtw89_tas_fw_timer_enable()`, `rtw89_sar_init()`, and `rtw89_sar_track()`. The central dispatch table is `rtw89_sar_handlers[]`, whose entries define a SAR source description, source fixed-point factor, and `query_sar_config()` callback. The code uses `struct rtw89_sar_cfg_common`, `struct rtw89_sar_cfg_acpi`, ACPI SAR table/entry/indicator structures, `struct rtw89_sar_parm`, and `struct rtw89_tas_info`.

## Control Flow
Initialization calls `rtw89_sar_init()`, which first attempts ACPI SAR evaluation and then initializes TAS policy from ACPI DSM if the chip supports it. Common SAR arrives through `rtw89_ops_set_sar_specs()`, validates the nl80211 SAR type and frequency-range indices, fills `sar_common`, applies it as the highest-priority source, reprograms chip TX power, and resets TAS. Runtime TX power queries call `rtw89_query_sar()`, select the active source, query per-channel config, apply TAS offsets for DPR on/off states, and clamp/convert the result into MAC units. Periodic tracking calls `rtw89_sar_track()`, which updates dynamic ACPI indicators and TAS rolling state, then reprograms TX power when anything changes.

## Dependencies
This file depends on ACPI helpers (`rtw89_acpi_evaluate_sar()`, dynamic SAR indicators, DSM TAS policy), regulatory helpers (`rtw89_regd_get()`), channel context (`rtw89_chan_get()`), firmware TAS trigger H2C, chip TX power programming, util dBm/linear conversion helpers, and mac80211/cfg80211 SAR types.

## Integration Points
cfg80211 reaches this file through the rtw89 SAR operation. Debugfs or diagnostic paths can call the print helpers. Channel context and scan transitions call TAS callbacks to force static SAR around MCC and scan windows. The TX power code calls `rtw89_query_sar()` while holding the wiphy mutex.

## Risks
Frequency-to-subband mapping is policy-sensitive, especially the 6 GHz span case where a channel can cross two SAR subbands. ACPI table selection is per-path and per-regulatory-domain, so stale dynamic indicators can over- or under-limit power. TAS history depends on environment-monitor TX ratio and fixed-point dBm conversions; unit mismatches would directly affect transmit power. Locking is also important because source updates use `rtw89_sar_set_src()` and query paths assert the wiphy lock after probe.

## Test/Build Signals
Build signals include successful compilation of `sar.c` with `sar.h`, ACPI, firmware, phy, reg, and util declarations. Runtime signals are SAR debug logs, `rtw89_print_sar()` output, TAS state logs, cfg80211 SAR set success/failure, and visible chip TX power reprogramming after SAR or TAS changes.
