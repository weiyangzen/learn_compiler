# Research: sources/linux/drivers/video/fbdev/via/via_clock.h

## Purpose
`via_clock.h` defines the abstract VIA clock/PLL interface used by hardware mode setting.

## Important APIs/Data Structures
It defines `enum via_clksrc`, `struct via_pll_config`, and `struct via_clock`. The function table contains callbacks for primary and secondary clock state/source/PLL state/PLL programming plus engine PLL state/programming. Inline helpers compute internal and output PLL frequency from reference frequency and PLL config.

## Control Flow
No runtime flow exists in the header except inline arithmetic. Implementations call `via_clock_init()` to fill the function table and then use callbacks without hard-coding chip-specific PLL operations.

## Dependencies
It includes Linux types and relies on chip constants supplied to `via_clock_init()` by callers.

## Integration Points
`via_clock.c` fills this table. Lower-level mode-set code uses the table to program display clocks while `lcd.c` and `viafbdev.c` trigger mode changes that eventually depend on it.

## Risks
The callback table permits dummy/no-op functions for undocumented platforms, so callers must not assume every operation changes hardware. Arithmetic helpers can divide by zero if passed invalid divisors.

## Test/Build Signals
Compile validation checks callback signatures. Runtime tests should compare requested pixel clocks with measured/observed display stability across supported chips and PLL sources.
