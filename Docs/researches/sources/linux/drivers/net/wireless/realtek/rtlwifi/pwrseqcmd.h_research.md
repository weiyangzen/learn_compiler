# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/pwrseqcmd.h

## Purpose
`pwrseqcmd.h` defines the compact command format used by rtlwifi power-sequence tables and declares the parser implemented in `core.c`.

## Important APIs/Data Structures
- Command values are `PWR_CMD_READ`, `PWR_CMD_WRITE`, `PWR_CMD_POLLING`, `PWR_CMD_DELAY`, and `PWR_CMD_END`.
- Base address selectors identify MAC, USB, PCIE, and SDIO blocks.
- Interface, fabrication, and cut masks allow one table to contain commands for multiple buses, fabs, and silicon cuts.
- `enum pwrseq_delay_unit` distinguishes microsecond and millisecond delays.
- `struct wlan_pwr_cfg` packs offset, cut mask, fab mask, interface mask, base, command, mask, and value fields.
- Getter macros abstract direct bitfield access in the parser.

## Control Flow
The parser walks an array of `struct wlan_pwr_cfg`, filters entries by fab/cut/interface masks, executes read/write/polling/delay commands, and exits on `PWR_CMD_END`.

## Dependencies
The header includes `wifi.h` for common rtlwifi types and declares `rtl_hal_pwrseqcmdparsing()` with `struct rtl_priv`.

## Integration Points
- Hardware-specific power sequence tables include this header and pass arrays to `rtl_hal_pwrseqcmdparsing()`.
- `core.c` uses the getter macros to implement table-driven register sequencing.

## Risks
- `struct wlan_pwr_cfg` uses bitfields; layout assumptions must remain compiler/kernel compatible for static initializers.
- Polling commands can fail after a fixed retry count; table authors must ensure masks and values match hardware status semantics.
- `base` is defined but the observed parser writes directly to the offset, so table offsets must already match the intended address space.

## Test/Build Signals
- Build validates table initializers and parser declaration.
- Runtime validation is successful chip power-on/off sequencing without parser timeout warnings.
