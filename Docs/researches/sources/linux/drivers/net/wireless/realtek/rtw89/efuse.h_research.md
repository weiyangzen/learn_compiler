# Research: sources/linux/drivers/net/wireless/realtek/rtw89/efuse.h

## Purpose

`efuse.h` declares the shared rtw89 eFuse interface and constants used by AX and BE eFuse parsers. It provides common block configuration, version/CV masks, generation-specific parser entry points, eFuse state conversion hooks, firmware secure-boot readers, and MSS recognition helpers.

## Important APIs/Data Structures

- `RTW89_EFUSE_BLOCK_ID_MASK`, `RTW89_EFUSE_BLOCK_SIZE_MASK`, and `RTW89_EFUSE_MAX_BLOCK_SIZE` define the packed block offset/size format used by BE block parsing.
- `EF_FV_OFSET`, `EF_FV_OFSET_BE_V1`, `EF_CV_MASK`, and `EF_CV_INV` identify where eFuse version/CV data is read and how invalid values are detected.
- `struct rtw89_efuse_block_cfg` stores a packed block offset and byte size for logical eFuse block extraction.
- AX APIs: `rtw89_parse_efuse_map_ax()`, `rtw89_parse_phycap_map_ax()`, `rtw89_cnv_efuse_state_ax()`, and `rtw89_efuse_read_fw_secure_ax()`.
- BE APIs: `rtw89_parse_efuse_map_be()`, `rtw89_parse_phycap_map_be()`, `rtw89_cnv_efuse_state_be()`, `rtw89_efuse_read_fw_secure_be()`, and `rtw89_efuse_read_ecv_be()`.
- Shared APIs: `rtw89_read_efuse_ver()` and `rtw89_efuse_recognize_mss_info_v1()`.

## Control Flow

This header has no executable control flow beyond normal include guarding. It defines the contract used by chip-generation initialization code: parse the logical eFuse map, parse PHY capability data, optionally convert the eFuse state around low-level access, read the eFuse version/CV, and read firmware secure-boot metadata with the generation-appropriate helper.

## Dependencies

The header includes `core.h` for `struct rtw89_dev` and common driver types. It depends on kernel bitfield macros such as `GENMASK()`. The declarations are implemented across `efuse.c` and `efuse_be.c`, and the block configuration type is consumed by BE chip data through `rtwdev->chip->efuse_blocks`.

## Integration Points

Generation-specific chip operation tables and initialization paths include this header to select AX or BE parsing functions. `efuse_be.c` uses the common block masks and BE CV offset, while `efuse.c` uses the AX CV offset and exports the shared MSS v1 recognizer. Other driver modules can call the declared version and secure-boot helpers without depending on the physical eFuse access implementation.

## Risks

The name `EF_FV_OFSET` is misspelled but part of the local API; renaming it mechanically would require touching all users. The packed block offset format couples header masks to chip data, so bad block IDs or sizes can lead to incorrect logical extraction. AX and BE functions share similar names but different hardware requirements, so selecting the wrong generation helper would touch the wrong registers or parse the wrong header format.

## Test/Build Signals

Compilation of both AX and BE rtw89 objects is the primary signal that declarations match their definitions. Runtime initialization should show that each chip generation calls its matching parse and secure-reader functions. Static checks should confirm no block size exceeds `RTW89_EFUSE_MAX_BLOCK_SIZE` and that CV readers treat `EF_CV_INV` as an absent/invalid eFuse version.
