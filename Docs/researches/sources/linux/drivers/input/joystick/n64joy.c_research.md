# Research: sources/linux/drivers/input/joystick/n64joy.c

## Purpose
This platform driver supports up to four Nintendo 64 controllers connected to the console SI/PIF hardware. It scans controllers at boot and polls them with SI DMA, exposing each connected controller as an input device.

## Important APIs/data structures
`struct n64joy_priv` owns the aligned SI buffer, timer, mutex, input devices, mapped SI registers, and open count. `struct joydata` overlays PIF response words with controller ID/error fields and bitfields for buttons and signed stick axes. `polldata[]` and `scandata[]` are PIF command blocks.

## Control flow
`n64joy_probe()` maps SI registers, sends scan commands via `n64joy_exec_pif()`, detects controllers with ID `0x0500`, allocates/registers one input device per found port, and returns `-ENODEV` if none exist. Input open starts a 16 ms timer on the first opener; `n64joy_poll()` executes the poll command, reports buttons and ABS_X/ABS_Y for each registered controller, syncs, and reschedules. Close stops the timer after the last opener.

## Dependencies
The file depends on N64-specific SI/PIF register layout, DMA cache maintenance helpers, MMIO accessors, platform resources, timers, mutexes, and input core APIs. It is `__init`-oriented and has no module unload path.

## Integration points
It registers a platform driver named `n64joy` via `platform_driver_probe()`. Input devices use `BUS_HOST`, fixed physical names `n64joy/portN`, and are children of the platform device.

## Risks
`n64joy_exec_pif()` busy-waits for SI DMA/IO completion with interrupts disabled during critical register programming. The driver assumes controllers are not hotpluggable and only scans during init. Failure cleanup unregisters devices but does not free `priv` explicitly on success or some failure paths, relying on the no-unload design may still leave leak concerns.

## Test/build signals
Build on the N64 target with platform resource support. Runtime signs are the connected-controller count log, correct detection by ID, 16 ms polling only while open, stable signed stick axis values, and clean failure when no controllers are present.
