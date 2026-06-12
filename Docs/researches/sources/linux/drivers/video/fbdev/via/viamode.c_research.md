# Research: sources/linux/drivers/video/fbdev/via/viamode.c

## Purpose
`viamode.c` provides VIA chip-specific common register initialization tables, a VGA initial table, resolution patch tables, and supported fbdev mode databases.

## Important APIs/Data Structures
It defines arrays such as `CN400_ModeXregs`, `CN700_ModeXregs`, `KM400_ModeXregs`, `CX700_ModeXregs`, `VX855_ModeXregs`, `CLE266_ModeXregs`, `PM1024x768`, `res_patch_table`, `VPIT`, `viafb_modes[]`, and `viafb_rb_modes[]`. Public functions are `viafb_get_best_mode()` and `viafb_get_best_rb_mode()`.

## Control Flow
The file is mostly data. `get_best_mode()` scans a mode array for matching resolution and chooses the refresh rate closest to the requested refresh. Public wrappers call it for normal and reduced-blanking mode tables.

## Dependencies
It includes `linux/via-core.h` and `global.h`, and uses `struct io_reg`, `struct patch_table`, `struct VPITTable`, and fbdev video-mode structures.

## Integration Points
`viafbdev.c` uses mode lookup during option validation, default mode selection, and `fb_check_var()`. `lcd.c` uses `viafb_get_best_mode()` for panel-native timing. Low-level mode setup consumes chip register tables and counts.

## Risks
Mode tables are static and may not match all EDID modes. Duplicate or unusual entries, such as special OLPC 1200x900 timing, can influence closest-refresh selection. Register tables are chip-specific magic constants.

## Test/Build Signals
Build checks exported count variables and table declarations in `viamode.h`. Runtime validation should try every advertised mode, reduced-blanking modes, and unsupported modes to confirm validation and timing programming.
