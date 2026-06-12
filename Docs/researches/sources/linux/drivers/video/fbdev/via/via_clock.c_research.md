# Research: sources/linux/drivers/video/fbdev/via/via_clock.c

## Purpose
`via_clock.c` implements clock and PLL programming helpers for different VIA graphics chip families and initializes a function table used by mode-setting code.

## Important APIs/Data Structures
Important helpers encode PLL configs for CLE266, K800-era, and VX855/VX900 hardware, write primary/secondary/engine PLL registers, set clock/PLL power state, and select clock sources. The public API is `via_clock_init(struct via_clock *clock, int gfx_chip)`.

## Control Flow
`via_clock_init()` switches on `gfx_chip` and populates callbacks in `struct via_clock`. Old CLE266/K400 get real PLL programming but dummy state/source functions. K800 through VX800 get K800 encoders and real state/source functions. VX855/VX900 get VX855-style PLL encoders. On OLPC, primary and secondary clock-state callbacks are replaced with no-ops to avoid suspend/resume instability.

## Dependencies
It includes Linux kernel and VIA core headers plus `via_clock.h`, `global.h`, and `debug.h`. It depends on register helpers such as `via_write_reg()` and `via_write_reg_mask()`.

## Integration Points
Low-level hardware mode code calls into the initialized `via_clock` callbacks when setting display and engine clocks. `lcd.c` indirectly relies on this via `viafb_set_vclock()`.

## Risks
PLL programming is chip-specific and underdocumented. Dummy functions only log warnings, so unsupported state/source operations may appear to succeed. Incorrect PLL encoding can produce unstable or blank displays.

## Test/Build Signals
Compile covers callback signatures. Runtime validation needs mode sets at several pixel clocks per chip family, engine acceleration after engine PLL setup, and OLPC suspend/resume stability.
