# Research: sources/linux/drivers/video/backlight/locomolcd.c

## Purpose
`locomolcd.c` controls LCD power and backlight on Sharp Collie/Locomo-based devices. It programs Locomo GPIO/frontlight registers and exposes a backlight device.

## Important APIs/Data Structures
The driver uses global `locomolcd_bl_device`, `locomolcd_dev`, current intensity, and suspend flags. `locomobl_data` implements backlight update/get. `locomolcd_power()` is exported for panel power control.

## Control Flow
Locomo driver probe stores the device, registers a backlight with max 4, powers the LCD path on, and applies brightness. `locomolcd_on()` and `locomolcd_off()` manipulate Locomo GPIO and frontlight registers with delays. Brightness updates respect suspend state and write frontlight duty cycles. Suspend powers off and marks suspended; resume powers on and restores brightness.

## Dependencies
It depends on the Locomo bus/device API, backlight core, delay helpers, PM sleep, and platform-specific register definitions.

## Integration Points
It registers as a `locomo_driver` for the Collie LCD device and exports `locomolcd_power()` for other platform code.

## Risks
Global state means only one device instance is supported. LCD power and backlight are tightly coupled, so external callers of `locomolcd_power()` can affect backlight state. Direct register writes are hardware-specific and have limited error reporting.

## Test/Build Signals
Build requires Locomo platform support. Runtime signals include Locomo driver probe, backlight registration, visible four-step brightness control, and correct suspend/resume power sequencing.
