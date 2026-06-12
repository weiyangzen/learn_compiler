# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723com/fw_common.h

## Purpose
This header defines shared RTL8723 firmware-download registers, page sizes, polling constants, firmware status bits, chip-version identifiers, H2C command IDs, and firmware helper prototypes.

## Important APIs/Data Structures
- Register constants: `REG_SYS_FUNC_EN`, `REG_MCUFWDL`, `REG_RSV_CTRL`, and `REG_HMETFR`.
- Firmware constants: `FW_8192C_PAGE_SIZE`, `FW_8723A_POLLING_TIMEOUT_COUNT`, `FW_8723B_POLLING_TIMEOUT_COUNT`, and `FW_8192C_POLLING_DELAY`.
- Status bits: `MCUFWDL_RDY`, `FWDL_CHKSUM_RPT`, and `WINTINI_RDY`.
- `enum version_8723e` enumerates 8723A/8723B chip variants.
- `enum rtl8723be_cmd` enumerates H2C commands for reserved pages, join reports, scan, power-save tuning, WoWLAN/AOAC, RSSI report, and RA mask.
- Prototypes expose firmware reset, download enable, page write, readiness polling, and complete download.

## Control Flow
The header has no flow. Runtime users call the prototypes in `fw_common.c`, passing the chip variant flag and timeout count appropriate to the specific RTL8723 device.

## Dependencies
- Requires `struct ieee80211_hw`, `u8`, `u32`, `bool`, and `BIT()` definitions from including kernel/rtlwifi headers.
- Shares some register names with chip-specific `reg.h` files, so definitions must remain compatible.

## Integration Points
- Included by `rtl8723be/sw.c` and firmware implementation code.
- H2C command IDs are used by chip-specific firmware command builders.
- Firmware status bits are central to probe and hardware initialization readiness.

## Risks
- H2C command values are firmware ABI; changing them breaks host-to-firmware communication.
- Duplicate register constants with chip-specific headers can drift.
- Timeout constants affect probe robustness on slow hardware or after reset.

## Test/Build Signals
- Build signal: prototypes match `fw_common.c`, and command IDs compile for H2C users.
- Runtime signal: firmware downloader sees checksum and ready bits, and H2C command IDs produce expected firmware behavior.
