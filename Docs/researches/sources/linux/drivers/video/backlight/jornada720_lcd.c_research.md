# Research: sources/linux/drivers/video/backlight/jornada720_lcd.c

## Purpose
`jornada720_lcd.c` exposes HP Jornada 710/720/728 LCD power and contrast controls through the LCD class. It complements the separate Jornada backlight driver.

## Important APIs/Data Structures
`jornada_lcd_props` implements `lcd_ops` for power, contrast, and max contrast. Constants define max contrast 255 and default contrast 128. Hardware operations use Jornada SSP helpers for contrast and panel power.

## Control Flow
Probe registers an LCD device named `jornada_lcd`, sets default power-on state and contrast, and stores the handle in platform data. Contrast setters clamp through the LCD core then send values over SSP. Power setters send panel-on or panel-off commands based on LCD power state.

## Dependencies
It depends on Jornada platform SSP functions, platform-device support, and the LCD class.

## Integration Points
It binds as platform driver `jornada_lcd` and exposes `/sys/class/lcd/.../lcd_power` and contrast attributes.

## Risks
The driver assumes a single platform LCD and has little recovery if SSP commands fail. Contrast reads and writes depend on hardware-specific semantics, so sysfs values may not map linearly to visible contrast.

## Test/Build Signals
Build requires LCD class support and Jornada platform headers. Runtime validation includes LCD class registration, visible panel power toggling, and contrast changing across the 0 to 255 range.
