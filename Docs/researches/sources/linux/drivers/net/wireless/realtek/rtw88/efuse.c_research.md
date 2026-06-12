# Research: sources/linux/drivers/net/wireless/realtek/rtw88/efuse.c

## Purpose
`efuse.c` reads the device efuse storage, converts the physical efuse stream into the logical efuse map, and delegates chip-specific parsing of that logical map. It also exposes a single-byte physical efuse read helper.

## Important APIs/Data Structures
- `rtw_parse_efuse_map()` is the top-level parser. It allocates physical and logical buffers, dumps efuse content, converts it, and calls `chip->ops->read_efuse()`.
- `rtw_read8_physical_efuse()` reads one physical efuse byte through `REG_EFUSE_CTRL` and returns `EFUSE_READ_FAIL` on timeout.
- `rtw_dump_physical_efuse_map()` iterates all physical efuse bytes, using grant on/off, bank selection, LDO configuration, and poll loops.
- `rtw_dump_logical_efuse_map()` decodes 1-byte and 2-byte efuse headers into logical word positions.
- Header macros classify invalid headers/content and map block/word indices into logical byte offsets.

## Control Flow
The parse path allocates `phy_map` and `log_map`, dumps physical bytes from hardware, initializes the logical map to `0xff`, decodes each efuse packet header, and writes enabled words into logical positions. Parsing stops at invalid/empty headers and returns `-EINVAL` if physical or logical bounds would be exceeded. Finally, chip-specific `read_efuse` consumes the logical map and populates driver efuse state.

## Dependencies
This file depends on `efuse.h` for public constants/prototypes, `debug.h` for error logging, and register/HCI accessors for `REG_EFUSE_CTRL`, `REG_LDO_EFUSE_CTRL`, and bitfield writes. It uses chip operations for efuse grant, LDO control, and final logical-map interpretation.

## Integration Points
The parsed efuse state feeds later firmware and MAC decisions, for example `fw.c` reads efuse RF/RFE information when building PHYDM firmware info. `efuse.h` exposes the physical-byte read helper to other bus or chip-specific code.

## Risks
The physical dump path returns early on timeout without calling `rtw_chip_efuse_grant_off()`, so callers rely on normal hardware behavior or outer recovery after `-EBUSY`. Logical parsing is highly dependent on efuse header format and bounds checks; incorrect physical/logical/protect sizes in `rtwdev->efuse` can cause parse failures. The pointer casts in `efuse.h` require the hardware capability buffer to be sufficiently aligned and sized.

## Test/Build Signals
Build signals are exported-symbol availability for `rtw_read8_physical_efuse()` and successful compilation of register bit macros. Runtime signals include successful physical dump, no `failed to dump efuse` or `failed to read efuse map` logs, and chip-specific efuse fields populated as expected.
