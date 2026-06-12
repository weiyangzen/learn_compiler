# Research: sources/linux/drivers/video/fbdev/via/via_utility.h

## Purpose
`via_utility.h` declares helper APIs used by VIA fbdev ioctl handling for device state, LCD expansion support, and gamma LUT operations.

## Important APIs/Data Structures
It declares `viafb_get_device_support_state()`, `viafb_get_device_connect_state()`, `viafb_lcd_get_support_expand_state()`, `viafb_set_gamma_table()`, `viafb_get_gamma_table()`, and `viafb_get_gamma_support_state()`.

## Control Flow
The header has no executable flow. It defines the callable surface that `viafbdev.c` uses inside the ioctl switch.

## Dependencies
It depends on Linux integer and bool types being available through include context.

## Integration Points
`viafbdev.c` is the primary caller. `via_utility.c` implements the functions and pulls in LCD/DVI/hardware state through `global.h`.

## Risks
The header is small, but these helpers are tied to private ioctl ABI expectations; changing signatures would break ioctl dispatch implementation.

## Test/Build Signals
Compile validation catches mismatched declarations. Runtime validation comes through private ioctl tests for support state, connect state, expansion support, and gamma.
