# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/fw.h

## Purpose
This header defines packed firmware ABI structures and constants used when building WILC1000 WID payloads for association, PMKID, frame registration, key installation, operation mode, P2P notice-of-absence, join parameters, external authentication, and NVMEM bank addressing.

## Important APIs/data structures
- Constants include WILC maximum station count, supported rates, PMKIDs, scanned channels, and NVMEM bank metadata.
- Packed structs include `wilc_assoc_resp`, `wilc_pmkid_attr`, `wilc_reg_frame`, `wilc_drv_handler`, WPA key payloads, `wilc_join_bss_param`, and `wilc_external_auth_param`.
- `get_bank_offset_from_bank_index()` maps a bank index to low/high NVMEM bank offsets.

## Control flow
The header has no runtime flow. Its packed structures are populated in HIF and cfg80211 code, then passed to firmware through WID configuration packets.

## Dependencies
It depends on Linux IEEE 802.11 definitions for Ethernet address length, SSID length, and PMKID length. HIF code depends on its structure layouts matching firmware expectations.

## Integration points
`hif.c` uses these structures for join requests, key WIDs, operation mode WIDs, frame registration, external auth, and association response parsing. `cfg80211.c` fills join/auth information using cfg80211 data and firmware ABI structs declared here.

## Risks
All packed layouts are firmware ABI. Field reordering, padding changes, or endian mistakes will break firmware commands. Flexible-array key structures require exact allocation sizes. NVMEM offset helper assumes the bank-index partitioning encoded in constants.

## Test/build signals
Build validation catches type names and flexible allocation use. Runtime signals include successful association, key installation, external authentication, PMKID programming, and firmware NVMEM access where used.
