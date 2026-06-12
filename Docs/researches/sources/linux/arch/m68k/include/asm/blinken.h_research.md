# Research: sources/linux/arch/m68k/include/asm/blinken.h

## Purpose
This header provides a tiny m68k LED control helper, currently for HP300 systems.

## Important APIs/Data Structures
The key exported state is `hp300_ledstate`, and the sole inline API is `blinken_leds(int on, int off)`. Constants are `HP300_LEDS` and the machine-detection dependency `MACH_IS_HP300`.

## Control Flow
`blinken_leds()` is straightforward: if the current machine is HP300, it ORs the requested `on` bits into `hp300_ledstate`, clears the requested `off` bits, then writes the inverted final state to the LED MMIO address using `out_8`.

## Dependencies
It depends on `asm/setup.h` for machine detection and `asm/io.h` for `out_8`.

## Integration Points
This helper is meant for debug/status indication code on HP300 machines. It is not a generic LED subsystem interface.

## Risks
The helper silently does nothing on non-HP300 systems, which is convenient but can hide accidental misuse. Because it writes a raw magic address, any platform mismatch would be hazardous.

## Test/Build Signals
Build signals are successful inclusion by HP300-specific code. Runtime validation is visible LED behavior matching requested bit changes.
