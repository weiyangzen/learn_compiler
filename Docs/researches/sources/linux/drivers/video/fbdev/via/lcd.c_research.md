# Research: sources/linux/drivers/video/fbdev/via/lcd.c

## Purpose
`lcd.c` manages VIA LVDS/LCD panel detection, panel-size setup, LCD scaling, LCD timing programming, output-interface selection, power sequencing, and integrated/external LVDS enable/disable.

## Important APIs/Data Structures
Public entry points include `viafb_init_lcd_size()`, `viafb_lvds_trasmitter_identify()`, `viafb_lcd_set_mode()`, `viafb_lcd_disable()`, `viafb_lcd_enable()`, `viafb_init_lvds_output_interface()`, and `viafb_lcd_get_mobile_state()`. Key private data includes CLE/K800 LCD scaling register descriptors, CLE266 power-sequence arrays, and `lvds_setting_information` / `lvds_chip_information` objects reached through `viaparinfo`.

## Control Flow
Panel setup maps `viafb_lcd_panel_id` to resolution, dual-edge, and dithering flags. Transmitter detection checks VT1636 on I2C ports, integrated CX700 LVDS layouts, then VT1631. Mode setting chooses a panel mode, initializes VT1636 if present, selects native or scaled timing, writes primary/secondary CRTC timing, loads fetch/FIFO registers, sets PLL clock, applies skew patches, and fixes pitch alignment. Enable/disable paths branch by CLE266, CX700 integrated LVDS, VT1636, or generic backlight/data-path registers.

## Dependencies
It depends on `linux/via-core.h`, `linux/via_i2c.h`, `global.h`, register helpers, mode tables, `vt1636.c` helpers, and global module parameters controlling panel ID, display layout, LCD mode, and output ports.

## Integration Points
`viafbdev.c` calls LCD helpers from mode setup, ioctl output toggles, and initialization. `vt1636.c` provides external LVDS operations and skew patching. `via_utility.c` queries mobile/panel support state through this file.

## Risks
The code is dominated by chip-specific register magic and global state. Missed chip/layout branches can power the wrong LVDS channel, apply invalid scaling, or use unsafe panel power sequencing. The function name `viafb_lvds_trasmitter_identify` contains a stable typo used by callers.

## Test/Build Signals
Build needs all global declarations and LVDS structs. Runtime validation should cover panel-ID fallbacks, CX700 integrated LVDS layouts, VT1636 on ports 0x31/0x2C, LCD expansion vs centering, dual-edge panels, and power-cycle behavior.
