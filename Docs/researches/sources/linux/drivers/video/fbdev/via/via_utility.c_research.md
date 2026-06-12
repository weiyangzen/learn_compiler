# Research: sources/linux/drivers/video/fbdev/via/via_utility.c

## Purpose
`via_utility.c` provides helper functions behind several private ioctls: supported/connected device reporting, LCD expansion support checks, and gamma LUT get/set/support operations.

## Important APIs/Data Structures
Public functions are `viafb_get_device_support_state()`, `viafb_get_device_connect_state()`, `viafb_lcd_get_support_expand_state()`, `viafb_set_gamma_table()`, `viafb_get_gamma_table()`, and `viafb_get_gamma_support_state()`.

## Control Flow
Support-state reporting starts with CRT and adds DVI/LCD when specific transmitter names are present. Connect-state reporting senses DVI and BIOS mobile state. LCD expansion checks current panel ID against requested resolution. Gamma set enables gamma by chip family, saves `SR1A`, writes 256 RGB entries to VGA LUT ports, optionally writes IGA2 gamma when multiple outputs are active, then restores `SR1A`. Gamma get reads 256 entries from the LUT.

## Dependencies
It includes `linux/via-core.h` and `global.h`; it relies on global `viaparinfo`, `viafb_DeviceStatus`, LCD/DVI helpers, VGA LUT I/O ports, and register access helpers.

## Integration Points
`viafbdev.c` calls these helpers from ioctl cases for device support/connect state, panel expansion, and gamma LUT commands. `lcd.c` provides mobile-state detection.

## Risks
Gamma operations use port I/O and global register state without explicit higher-level locking here. Support-state logic only recognizes specific transmitter enum values, so newer integrated LVDS/TMDS cases may be underreported.

## Test/Build Signals
Build validates helper prototypes in `via_utility.h`. Runtime tests should issue gamma get/set at 8, 16, 24, and 32 bpp, with single and SAMM displays, and verify support/connect ioctl outputs.
