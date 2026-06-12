# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/rate.h

## Purpose
This header declares the brcmsmac rate subsystem and defines inline helpers for interpreting ratespecs, MCS tables, PLCP fields, and legacy CCK/OFDM rate classifications.

## Important APIs/Data Structures
`struct brcms_mcs_info` stores 20/40 MHz rates, SGI variants, PHY control byte 3, and matching legacy OFDM rate for each MCS. The header exposes `rate_info`, default ratesets, and `mcs_table`.

Important macros define ratespec bit fields such as `RSPEC_RATE_MASK`, `RSPEC_MIMORATE`, `RSPEC_BW_MASK`, `RSPEC_STF_MASK`, `RSPEC_STC_MASK`, `RSPEC_SHORT_GI`, and override bits. Inline helpers include `mcs_2_txstreams`, `mcs_2_rate`, `rspec2rate`, `rspec_is40mhz`, `rspec_issgi`, `is_mcs_rate`, `is_ofdm_rate`, `is_cck_rate`, `ofdm_phy2mac_rate`, and `cck_phy2mac_rate`.

## Control Flow
The header's inline flow is mostly field extraction: check MCS versus legacy encoding, derive bandwidth and SGI, select the right MCS rate table column, and classify legacy rates by the shared `rate_info` table or CCK constants. Non-inline rateset manipulation and RX ratespec computation are delegated to `rate.c`.

## Dependencies
It includes `types.h`, `d11.h`, and `phy_hal.h`, and it relies on rateset definitions from `pub.h` being available in users. `ofdm_phy2mac_rate` depends on the PHY HAL's OFDM rate lookup table.

## Integration Points
TX header construction, RX status processing, STF decisions, and configuration paths use these helpers to convert between driver ratespecs, MCS indexes, PHY control fields, and 500 kbps legacy rate units.

## Risks
Inline helpers do not validate every index; callers must keep MCS and ratespec values within table bounds. Ratespec bit layout is a driver-wide contract, so changes must be coordinated with D11 header construction, RX decode, and PHY code. `is_ofdm_rate` uses `rate_info` and can misclassify if rate table values change.

## Test/Build Signals
Build users that include the header and link against `rate.c`. Test signals include correct rate conversion for all MCS indexes, SGI and 40 MHz rates, CCK/OFDM classification, ratespec field extraction, and PLCP-derived OFDM/CCK values.
