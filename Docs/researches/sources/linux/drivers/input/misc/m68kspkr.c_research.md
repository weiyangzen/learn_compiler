# Research: sources/linux/drivers/input/misc/m68kspkr.c

## Purpose
`m68kspkr.c` exposes the m68k machine beep facility as a Linux input sound device. It accepts `SND_BELL` and `SND_TONE` events and converts requested frequency into the low-level `mach_beep()` count value.

## Important APIs/Data Structures
The driver keeps a single global `m68kspkr_platform_device`. `m68kspkr_event()` is the key input callback; it validates `EV_SND`, handles `SND_BELL` by defaulting to 1000 Hz, computes a PIT-style divisor using `1193182 / value`, and calls `mach_beep(count, -1)`.

## Control Flow
Module init first checks that `mach_beep` exists, registers a platform driver, allocates and adds a matching platform device, and unwinds both on failure. Probe allocates an input device, sets `EV_SND` capability for bell and tone, registers it, and stores it as platform data. Remove and shutdown both turn the speaker off by sending a zero bell event.

## Dependencies
This file depends on m68k architecture hooks from `asm/machdep.h`, low-level I/O headers, the platform bus, and the input subsystem. It only works on platforms that provide `mach_beep`.

## Integration Points
It integrates with userspace through the input sound event interface and with architecture code through `mach_beep`. The platform device is self-created by the module rather than discovered from firmware.

## Risks
The implementation returns `-1` for unsupported events rather than a conventional errno. Frequency range filtering silently turns off the beep outside 21 to 32766 Hz. The driver is entirely dependent on the architecture callback and has no runtime fallback if machine beep support is absent.

## Test/Build Signals
Build should be limited to m68k-capable configurations with input and platform support. Runtime signals include init returning `-ENODEV` when `mach_beep` is missing, successful registration of "m68k beeper", audible tone/bell events, and speaker shutdown on remove, module exit, and shutdown.
