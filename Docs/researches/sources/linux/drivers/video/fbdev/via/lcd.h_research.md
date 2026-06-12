# Research: sources/linux/drivers/video/fbdev/via/lcd.h

## Purpose
`lcd.h` declares LCD/LVDS constants and the public LCD control functions used by the VIA fbdev driver.

## Important APIs/Data Structures
It defines VT1631/VT3271 ID constants, named LCD panel IDs for common fixed-panel resolutions, and prototypes for LCD enable/disable, size initialization, LVDS output-interface initialization, mode setting, transmitter identification, and mobile-state detection.

## Control Flow
The header itself has no executable flow. It exposes the LCD lifecycle used elsewhere: identify transmitter, initialize panel dimensions and output interface, set LCD mode, then enable or disable panel output.

## Dependencies
The prototypes require `lvds_setting_information`, `lvds_chip_information`, `fb_var_screeninfo`, and Linux integer types, normally provided through `global.h` and surrounding include order.

## Integration Points
`viafbdev.c`, `ioctl.c`, `via_utility.c`, and mode-setting paths depend on these declarations for LCD control. `vt1636.h` overlaps with several VT1636 LVDS prototypes.

## Risks
Duplicated declarations and implicit dependencies on structs from other headers make include-order mistakes likely. Panel ID values are ABI-visible through ioctl/module parameters, so changing them would alter user configuration semantics.

## Test/Build Signals
Header validation comes from compiling LCD callers. Runtime tests should ensure panel IDs passed through module parameters map to expected resolutions and that LCD enable/disable ioctls still link to the correct implementation.
