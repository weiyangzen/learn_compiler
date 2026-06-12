# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/rate.c

## Purpose
This file implements brcmsmac rate-table data and rateset manipulation. It maps legacy and MCS rates to PHY encodings, builds default ratesets for PHY/band/bandwidth combinations, filters rates against hardware support, computes receive ratespecs from PLCP/RX headers, and controls MCS availability by stream count and bandwidth.

## Important APIs/Data Structures
Global tables include `rate_info`, `mcs_table`, `cck_ofdm_mimo_rates`, `ofdm_mimo_rates`, `cck_ofdm_rates`, `gphy_legacy_rates`, `ofdm_rates`, and `cck_rates`. Local `struct legacy_phycfg` and `legacy_phycfg_table` map legacy rates to PHY control byte 3.

Public functions are `brcms_c_rate_hwrs_filter_sort_validate`, `brcms_c_compute_rspec`, `brcms_c_rateset_copy`, `brcms_c_rateset_filter`, `brcms_c_rateset_default`, `brcms_c_rate_legacy_phyctl`, `brcms_c_rateset_mcs_upd`, `brcms_c_rateset_mcs_clear`, `brcms_c_rateset_mcs_build`, and `brcms_c_rateset_bw_mcs_filter`.

## Control Flow
Rateset filtering first records requested valid legacy rates in a lookup array, then repopulates the rateset in hardware-supported order and intersects MCS bitmaps with the hardware rateset. Default rateset construction chooses a base table from PHY type, band, bandwidth, and CCK-only settings, prunes MCS by TX stream count, applies filtering, and validates the result.

RX ratespec computation reads PHY type and frame type from `d11rxhdr`, decodes CCK, OFDM, or pre-N/MIMO PLCP fields, marks MCS rates with `RSPEC_MIMORATE`, and records 40 MHz and SGI bits when present.

## Dependencies
The file depends on `brcmu_wifi.h` rate constants, `brcmu_utils.h` bit operations, D11 RX/PLCP definitions from `d11.h`, public rateset structures from `pub.h`, and inline helpers/macros from `rate.h`.

## Integration Points
MAC setup uses default/filter functions to advertise and program rates. RX handling uses `brcms_c_compute_rspec` to convert hardware headers into ratespecs. TX header generation and PHY control paths use legacy PHY control and MCS table data.

## Risks
Rate values index `rate_info`, so masking and bounds checks must remain correct. MCS table access assumes callers pass MCS values within `MCS_TABLE_SIZE`. `brcms_c_compute_rspec` leaves an initialized default if it sees unsupported frame types, so callers need to treat unexpected PHY status carefully. The default-rate logic embeds regulatory and PHY assumptions for 2G/5G, CCK, OFDM, N, LCN, SSN, and HT operation.

## Test/Build Signals
Compile brcmsmac rate users. Unit-style checks should cover rateset sorting with basic-bit preservation, invalid rate removal, MCS intersection, stream-count pruning, 20/40 MHz MCS32 filtering, default ratesets for each PHY/band combination, legacy PHY control lookup, and PLCP decode for CCK, OFDM, MCS, SGI, and 40 MHz RX frames.
