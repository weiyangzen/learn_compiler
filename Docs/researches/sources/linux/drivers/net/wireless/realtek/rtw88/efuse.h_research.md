# Research: sources/linux/drivers/net/wireless/realtek/rtw88/efuse.h

## Purpose
`efuse.h` defines efuse hardware capability constants, bitfield extraction helpers, and the public efuse parsing/read APIs used by the rtw88 driver.

## Important APIs/Data Structures
- `EFUSE_HW_CAP_*` constants describe decoded hardware capabilities such as ignored capability, VHT protocol, 80 MHz support, and 40 MHz support.
- `EFUSE_READ_FAIL` is the sentinel byte used when physical efuse reads time out.
- `GET_EFUSE_HW_CAP_HCI()`, `GET_EFUSE_HW_CAP_BW()`, `GET_EFUSE_HW_CAP_NSS()`, `GET_EFUSE_HW_CAP_ANT_NUM()`, and `GET_EFUSE_HW_CAP_PTCL()` extract fields from the hardware capability data.
- `rtw_parse_efuse_map()` and `rtw_read8_physical_efuse()` are the exported entry points implemented in `efuse.c`.

## Control Flow
The header itself has no runtime flow. Its macros decode fixed bit ranges from the second 32-bit word of an efuse capability buffer, while callers invoke the parser or physical byte reader when initializing efuse state or servicing bus/chip-specific reads.

## Dependencies
The macros depend on little-endian bit helpers such as `le32_get_bits()` and `GENMASK()`. The prototypes depend on the driver core `struct rtw_dev`.

## Integration Points
`efuse.c` provides the declared functions. Firmware setup in `fw.c` later consumes parsed efuse fields through `rtwdev->efuse`, especially RF/RFE information passed to firmware PHYDM commands.

## Risks
The hardware capability macros cast arbitrary buffer pointers to `__le32 *` and index word `0x01`; callers must provide a buffer that is at least two little-endian words and suitably accessible. Misinterpreting efuse capability bit layout would propagate wrong HCI, bandwidth, NSS, antenna, or protocol capabilities into device setup.

## Test/Build Signals
Compile signals are availability of endian bitfield helpers and matching function definitions in `efuse.c`. Runtime validation should confirm efuse capability fields match expected chip configuration and that failed physical reads return `EFUSE_READ_FAIL`.
