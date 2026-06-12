# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_HWConfig.h

## Purpose
`odm_HWConfig.h` declares the RTL8723BS RX PHY status report layout and hardware configuration entry points.

## Important APIs/Data Structures
- `struct phy_rx_agc_info_t` defines endian-dependent AGC gain/trsw bitfields.
- `struct phy_status_rpt_8192cd_t` maps the raw PHY status bytes for path AGC, PWDB, CFO, EVM, SNR, CSI, and antenna selection bits.
- Functions include `odm_phy_status_query()`, `ODM_ConfigRFWithHeaderFile()`, `ODM_ConfigRFWithTxPwrTrackHeaderFile()`, `ODM_ConfigBBWithHeaderFile()`, `ODM_ConfigFWWithHeaderFile()`, and `odm_signal_scale_mapping()`.

## Control Flow
The header defines the raw report shape consumed by `odm_HWConfig.c`; callers pass `phy_status` bytes plus packet metadata, and the parser fills `odm_phy_info` and updates ODM RSSI state. Config APIs are called during initialization to apply generated tables.

## Dependencies
It depends on `ODM_ENDIAN_TYPE`, ODM enums, `enum rf_path`, `struct dm_odm_t`, `struct odm_phy_info`, and `struct odm_packet_info`.

## Integration Points
RX descriptor/status handling includes this header through `odm_precomp.h`. Chip initialization uses the config APIs to route table types to generated register-setting code.

## Risks
The bitfield layout is compiler- and endian-sensitive; any mismatch corrupts parsed PHY status. `ODM_ConfigFWWithHeaderFile()` is declared here but not implemented in the researched files, so consumers must rely on another translation unit or avoid it.

## Test/Build Signals
Build should verify that declarations match available implementations. Runtime validation should compare parsed RSSI/EVM/SNR against known PHY status samples and ensure configuration APIs return `HAL_STATUS_SUCCESS` while applying expected tables.
