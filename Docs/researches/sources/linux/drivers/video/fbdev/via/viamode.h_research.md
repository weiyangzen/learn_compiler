# Research: sources/linux/drivers/video/fbdev/via/viamode.h

## Purpose
`viamode.h` declares VIA register initialization table types, external mode-table arrays/counts, the VGA initial table, and mode lookup APIs.

## Important APIs/Data Structures
It defines `struct VPITTable` and `struct patch_table`, declares `NUM_TOTAL_*` count variables, chip-specific `struct io_reg` arrays, `PM1024x768`, `res_patch_table`, `VPIT`, `viafb_get_best_mode()`, and `viafb_get_best_rb_mode()`.

## Control Flow
The header has no executable flow. It lets hardware setup code select register initialization arrays by chip and lets fbdev validation query mode support.

## Dependencies
It includes `global.h`, which supplies `struct io_reg` and related driver types.

## Integration Points
`hw.h`, `lcd.c`, `viafbdev.c`, and low-level mode setup use these declarations. Mode lookup is part of both user-requested mode validation and panel-native LCD timing.

## Risks
Array/count declarations must remain synchronized with `viamode.c`. Declaring `VX800_ModeXregs[]` while this subset only shows `VX855_ModeXregs[]` suggests cross-file dependency outside the listed files.

## Test/Build Signals
Compile and link validation catches missing arrays or count variables. Runtime tests should validate that each chip type selects the expected init table and that best-mode lookup behaves for exact and nearest-refresh cases.
