# Research: sources/linux/drivers/video/backlight/hp680_bl.c

## Purpose
`hp680_bl.c` provides backlight control for the HP Jornada 680 platform. It drives SuperH HD64461 GPIO/PWM-style registers directly and registers a platform backlight.

## Important APIs/Data Structures
The driver uses global state for current intensity, suspend state, and a spinlock. `hp680bl_ops` implements backlight update and cached intensity get. `hp680bl_send_intensity()` writes hardware registers under `bl_lock`.

## Control Flow
Module init registers a platform driver and platform device. Probe registers a raw backlight with max 255 and default 10, stores it in platform data, and sends the initial intensity. Backlight updates cache the requested brightness and write zero if suspended. Suspend marks suspended and disables output; resume clears the flag and sends the cached brightness. Remove forces intensity zero.

## Dependencies
It depends on Jornada/HD64461 machine headers, direct register macros, platform devices, spinlocks, PM sleep, and the backlight core.

## Integration Points
The module self-creates the `hp680-bl` platform device, so no external discovery is needed for the target machine. Userspace uses the standard backlight class.

## Risks
The hardware path is platform-specific and global, so only one instance is supported. Direct register access lacks abstraction and depends on the correct architecture configuration. Suspend state can make hardware output differ from requested brightness.

## Test/Build Signals
Build is only meaningful on configurations providing HD64461 register definitions. Runtime signals include successful self-registration, sysfs brightness changing the hardware, and suspend/resume preserving the cached intensity.
