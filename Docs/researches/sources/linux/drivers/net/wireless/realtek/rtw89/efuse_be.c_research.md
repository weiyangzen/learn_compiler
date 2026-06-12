# Research: sources/linux/drivers/net/wireless/realtek/rtw89/efuse_be.c

## Purpose

`efuse_be.c` implements BE-generation rtw89 eFuse handling. It manages BE-specific eFuse power and state transitions, dumps physical eFuse data through DDV or DAV paths, parses BE three-byte and ADIE two-byte physical headers into selected logical blocks, reads PHY capability regions, decodes BE secure-boot/MSS fields, and reads the BE eFuse CV into `rtwdev->hal.cv`.

## Important APIs/Data Structures

- `rtw89_parse_efuse_map_be()` is the main BE logical eFuse parser.
- `rtw89_parse_phycap_map_be()` reads the BE PHY capability area and dispatches to `chip->ops->read_phycap`.
- `rtw89_cnv_efuse_state_be()` toggles BT disable/control state and waits for the whole system to become active when leaving idle.
- `rtw89_efuse_read_fw_secure_be()` reads the BE secure eFuse region, validates secure-boot crypt selection, calls the shared v1 MSS recognizer, and sets secure-boot fields.
- `rtw89_efuse_read_ecv_be()` reads the aligned word containing `EF_FV_OFSET_BE_V1` and stores the extracted CV in `rtwdev->hal.cv`.
- `rtw89_eeprom_parser_be()` parses a physical stream into one requested logical block using `struct rtw89_efuse_block_cfg`.
- Local constants define BE secure-byte offsets, secure-boot crypt selector format, security region size, and `sb_sel_mgn` values.

## Control Flow

BE physical access begins in `rtw89_dump_physical_efuse_map_be()`. It converts eFuse state to active, then chooses DAV or DDV. DDV requires 4-byte aligned address and size, enables BE eFuse power-cut state, writes the address to `R_BE_EFUSE_CTRL`, polls `B_BE_EF_RDY`, reads a 32-bit data register, and stores little-endian words into the map. DAV mirrors the AX xtal-SI byte-at-a-time path. On success the map can be hex-dumped and the eFuse state is converted back to idle.

`rtw89_parse_efuse_map_be()` checks BE autoload status, allocates normal and optional DAV physical maps, dumps them, selects the HCI digital block according to USB versus PCIe/SDIO, and parses that block plus the RF block. `rtw89_parse_logical_efuse_block_be()` allocates a logical buffer sized from `chip->efuse_blocks[block]`, asks `rtw89_eeprom_parser_be()` to fill only that logical block, hex-dumps it, and passes it to `chip->ops->read_efuse()`.

`rtw89_eeprom_parser_be()` decodes the target page and byte range from the packed block config. For ADIE blocks it consumes two-byte DAV-style headers; for other pages it consumes three-byte BE headers with page, offset, and word-enable fields. It validates the block index, advances through enabled two-byte words, copies only the requested byte range into the caller's logical map, and handles unaligned first/last bytes.

Secure-boot reading dumps four bytes starting at the BE secure region. If the SB crypt selector is still default, it exits without enabling secure boot. Otherwise `get_sb_cryp_sel_idx()` validates a mirrored selector encoding and maps it to `sb_sel_mgn`; the externalPN/serial bytes are then decoded through `rtw89_efuse_recognize_mss_info_v1()`. CV reading uses a four-byte aligned dump because BE DDV access requires aligned four-byte operations.

## Dependencies

The file includes `debug.h`, `efuse.h`, `mac.h`, and `reg.h`. It depends on BE register definitions such as `R_BE_EFUSE_CTRL`, `R_BE_EFUSE_CTRL_1_V1`, `R_BE_EFUSE_CTRL_2_V1`, `R_BE_SYS_ISO_CTRL`, `R_BE_WL_BT_PWR_CTRL`, `R_BE_IC_PWR_STATE`, and `R_BE_SYS_WL_EFUSE_CTRL`. It also relies on chip metadata for physical/DAV eFuse sizes, PHY capability offset/size, security-control size, eFuse block configs, chip ID/CV quirks, HCI type, and chip operation callbacks.

## Integration Points

BE chip initialization uses these functions through the shared declarations in `efuse.h`. The parser feeds HCI-specific digital eFuse data and RF eFuse data into `chip->ops->read_efuse()`, while PHY capability data goes to `chip->ops->read_phycap()`. Secure-boot setup shares `rtw89_efuse_recognize_mss_info_v1()` from the AX implementation and populates `rtwdev->fw.sec`. The exported `rtw89_efuse_read_ecv_be()` lets other BE setup code establish the chip CV before later register/power quirks depend on it.

## Risks

DDV access enforces four-byte alignment; callers must align version reads and avoid odd ranges. Like the AX DDV path, an early error can bypass the disable power-cut sequence, leaving recovery to higher layers. `rtw89_dump_physical_efuse_map_be()` ignores the return value of `rtw89_cnv_efuse_state_be()` and proceeds, so hardware state conversion failures may surface later as read timeouts. The BE logical parser is sensitive to malformed header lengths, page selection, and block config ranges. Secure-boot selector validation is intentionally strict; unexpected but valid future encodings would be treated as invalid until the parser is updated.

## Test/Build Signals

Build signals include successful BE-driver compilation and symbol export for `rtw89_efuse_read_ecv_be`. Runtime signals are successful autoload detection, aligned DDV dumps without `-EINVAL`, correct parsing of USB versus PCIe/SDIO HCI digital blocks, successful RF block parsing, valid PHY capability callback results, secure-boot debug output with expected MSS and SB selector fields, and `rtwdev->hal.cv` changing only when the eFuse CV field is valid.
