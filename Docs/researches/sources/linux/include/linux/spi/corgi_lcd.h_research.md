# Research: sources/linux/include/linux/spi/corgi_lcd.h

## Purpose
This header defines platform data and helper declarations for the Corgi LCD SPI-connected display/backlight support.

## Important APIs/data structures
It defines display mode constants `CORGI_LCD_MODE_QVGA` and `CORGI_LCD_MODE_VGA`. `struct corgi_lcd_platform_data` contains initial mode, maximum/default intensity, a limit mask, and callbacks for intensity notification and battery kick. `corgi_lcd_limit_intensity()` exposes a global intensity limit helper.

## Control flow
Platform data configures initial display mode and backlight intensity behavior. The driver can call platform callbacks when intensity changes or when battery-related work is needed. Other code can request intensity limiting through `corgi_lcd_limit_intensity()`.

## Dependencies
It uses basic C types and callback pointers; no external includes are present.

## Integration points
The header connects Sharp Zaurus/Corgi board data with the SPI LCD driver and power/battery handling code.

## Risks
Callback implementations are board-specific and must tolerate driver call contexts. Incorrect intensity limits can reduce usability or exceed hardware/power constraints.

## Test/build signals
Build signals include board and LCD driver compilation. Runtime signals include correct mode selection, backlight defaulting, callback invocation, and intensity limiting.
