# Research: sources/linux/include/video/platform_lcd.h

## Purpose
`platform_lcd.h` defines a minimal generic platform-device LCD power-control interface.

## Important APIs/Data Structures
`struct plat_lcd_data` contains two callbacks: `probe(struct plat_lcd_data *)` for board-specific initialization and `set_power(struct plat_lcd_data *, unsigned int power)` for power state changes.

## Control Flow
An LCD platform driver receives or owns a `plat_lcd_data` instance, calls `probe()` during setup if present, and calls `set_power()` whenever the display power state changes.

## Dependencies
The header is self-contained in the shown source, with only a forward declaration before the struct definition. It does not include platform-device or LCD class headers.

## Integration Points
It integrates board-specific LCD power control with a generic platform LCD driver. The `power` value is passed through as an unsigned integer and must match the consumer's power-state convention.

## Risks
There is no include guard in the shown file and no null-safe wrappers. Callback presence and power-state interpretation are left to the driver and board data. The interface is intentionally small, so it does not express sequencing constraints such as reset, regulator, or backlight order.

## Test/Build Signals
Build signals are successful compilation of platform LCD data providers and consumers against the callback signatures. Runtime signals include probe success and visible power transitions when the callback receives expected power values.
