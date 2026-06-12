# Research: sources/linux/drivers/net/wireless/realtek/rtw89/efuse.c

## Purpose

`efuse.c` implements AX-generation rtw89 eFuse and PHY capability reading. It dumps physical eFuse bytes through DDV or DAV access paths, converts the physical eFuse stream into logical maps, dispatches chip-specific logical parsing callbacks, reads eFuse version/CV data, and derives firmware secure-boot/MSS metadata from selected eFuse bytes.

## Important APIs/Data Structures

- `enum rtw89_efuse_bank` selects Wi-Fi or Bluetooth eFuse banks for RTL8852A.
- `enum rtw89_efuse_mss_dev_type` encodes firmware secure-boot MSS device-type values found in eFuse.
- `rtw89_parse_efuse_map_ax()` is the main AX logical eFuse parser entry point.
- `rtw89_parse_phycap_map_ax()` reads the physical PHY capability region and passes it to `chip->ops->read_phycap`.
- `rtw89_read_efuse_ver()` reads `EF_FV_OFSET`, extracts `EF_CV_MASK`, and returns `-ENOENT` for invalid CV.
- `rtw89_efuse_recognize_mss_info_v1()` decodes v1 MSS secure metadata and is shared with BE code.
- `rtw89_efuse_read_fw_secure_ax()` reads the AX secure-selection bytes and sets `rtwdev->fw.sec`.
- Internal helpers cover bank switching, OTP burst mode, DDV power-cut sequencing, DAV xtal-SI reads, physical dump retry, and logical two-byte word parsing.

## Control Flow

Physical reads start with `rtw89_dump_physical_efuse_map()`, which retries up to five times around `__rtw89_dump_physical_efuse_map()`. The inner helper switches RTL8852A to the Wi-Fi eFuse bank and then chooses DAV or DDV. DDV enables the eFuse power-cut sequence for chips that need it, writes each byte address to `R_AX_EFUSE_CTRL`, polls `B_AX_EF_RDY`, and copies the low byte. DAV uses xtal-SI control registers to set address and mode, polls `XTAL_SI_RDY`, and reads `XTAL_SI_READ_VAL`.

`rtw89_parse_efuse_map_ax()` checks autoload status, allocates physical and logical maps for normal and optional DAV regions, dumps both physical maps, initializes the logical map to `0xff`, and calls `rtw89_dump_logical_efuse_map()` for each region. The logical parser walks physical headers until `0xff` terminators, decodes block index and word-enable bits, and copies enabled two-byte words into `log_map` at `block * 8 + word * 2`. The completed full logical map is optionally hex-dumped and passed to `chip->ops->read_efuse()` with `RTW89_EFUSE_BLOCK_IGNORE`.

`rtw89_parse_phycap_map_ax()` is simpler: if a chip advertises a PHY capability size, it dumps that physical range and calls `chip->ops->read_phycap()`. Secure-boot reading dumps two bytes at the AX secure addresses, ignores the all-`0xff` case, tries both legacy v0 index recognition and v1 MSS info recognition, and marks `secure_boot` when either format is valid.

## Dependencies

The file includes `debug.h`, `efuse.h`, `mac.h`, and `reg.h`. It depends on AX register definitions such as `R_AX_EFUSE_CTRL`, `R_AX_EFUSE_CTRL_1`, `R_AX_SYS_ISO_CTRL`, `R_AX_SYS_WL_EFUSE_CTRL`, and xtal-SI constants. It also relies on kernel allocation, bitfield helpers, `read_poll_timeout_atomic()`, `fsleep()`, and chip fields including eFuse sizes, DAV sizes, PHY capability offsets, chip ID/CV, and `chip->ops->read_efuse`/`read_phycap`.

## Integration Points

AX chip setup code calls `rtw89_parse_efuse_map_ax()` and `rtw89_parse_phycap_map_ax()` through generation-specific initialization paths. Firmware and secure-boot setup can call `rtw89_efuse_read_fw_secure_ax()` to populate `rtwdev->fw.sec`. `rtw89_read_efuse_ver()` is exported for other rtw89 modules. The v1 MSS recognition helper is exported through `efuse.h` and reused by `efuse_be.c`.

## Risks

DDV physical dumping returns immediately on poll failure without running the disable power-cut sequence, which means callers rely on success or later recovery to restore state. Logical parsing must reject physical/logical index overruns; an incorrect chip eFuse size or malformed physical stream can otherwise mis-map data. The DAV path reads one byte at a time through xtal-SI and can fail on any intermediate access. Secure metadata uses inverted bit encodings and special RTL8852B handling, so off-by-one or mask mistakes would silently select the wrong MSS index or device type.

## Test/Build Signals

Build signals include successful AX-driver compilation and no unresolved exported symbols for `rtw89_read_efuse_ver`. Runtime signals are autoload status setting `rtwdev->efuse.valid`, successful physical and logical map dumps under `RTW89_DBG_FW`, successful chip-specific `read_efuse` and `read_phycap` callbacks, clean `-ENOMEM`/`-EINVAL`/`-EBUSY` handling on allocation or hardware failures, and secure-boot debug output showing expected MSS fields for programmed devices.
