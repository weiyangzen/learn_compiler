# Research: sources/linux/drivers/video/backlight/corgi_lcd.c

## Purpose
`corgi_lcd.c` drives the Sharp Corgi/Spitz style LCD timing generator and companion backlight. It combines LCD power/mode control and a GPIO-regulated backlight path for older Sharp handheld platforms.

## Important APIs/Data Structures
`struct corgi_lcd` stores the SPI device, LCD and backlight devices, GPIO descriptors, intensity state, mode, and platform callbacks. `lcd_ops` expose power and mode changes; `backlight_ops` expose brightness updates. Register constants define the LCD timing generator protocol, while helper functions bit-bang an auxiliary I2C-like COM voltage DAC sequence over LCDTG registers.

## Control Flow
Probe allocates state, configures GPIO-controlled backlight resources, registers an LCD device and a backlight device, and powers the panel on. Power-on sequences program resolution, phase, polarity, COM voltage, and supply-control registers with delays. Power-off reverses supply and signal state. Backlight updates consider suspend and battery-low flags before writing GPIO/backlight intensity state.

## Dependencies
The driver depends on SPI, GPIO descriptors, the LCD class, the backlight class, delay helpers, and Sharp/Zaurus platform data or callbacks.

## Integration Points
It binds as `spi:corgi-lcd`, exports `corgi_lcd_limit_intensity()`, and registers both LCD and backlight class devices. Board code must provide correct GPIOs and platform details for panel mode and backlight control.

## Risks
The power sequence is highly panel-specific; ordering or delay changes can damage visibility or leave supplies active. Global state such as `the_corgi_lcd` and flag bits makes multi-device use unsafe. Battery-low limiting and suspend flags can make requested brightness differ from actual output.

## Test/Build Signals
Build signals include SPI, GPIO, LCD, and backlight APIs. Runtime validation is LCD/backlight registration, successful mode switching between QVGA/VGA paths, visible power cycling, and no GPIO/SPI transfer errors during suspend/resume.
