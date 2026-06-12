# Research: sources/linux/arch/arm/mach-omap1/board-sx1.h

## Purpose
Board-local SX1 header that centralizes Sofia chip register addresses, power-bit definitions, light limits, and prototypes for the board helper functions.

## Important APIs/Data Structures
- Register and bit macros such as `SOFIA_I2C_ADDR`, `SOFIA_POWER1_REG`, `SOFIA_MMC_POWER`, and `SOFIA_BACKLIGHT_REG`.
- Function prototypes for the exported helpers implemented in `board-sx1.c`.
- Prototype for `sx1_mmc_init()` provided by `board-sx1-mmc.c`.

## Control Flow
- No runtime logic; it supplies compile-time constants and interfaces to SX1 board code.

## Dependencies
- Uses `u8` types from the kernel include chain.
- Tightly coupled to `board-sx1.c` and `board-sx1-mmc.c`, which implement the declared helpers.

## Integration Points
- Makes the Sofia control surface reusable across multiple SX1-specific source files.
- Prevents duplicated magic numbers for power and lighting registers.

## Risks
- If the register map or bit definitions are wrong, the errors fan out into multiple board services because the same constants back USB, MMC, and light control.
- The header exposes cross-file dependencies directly, so API drift between declarations and implementations would be caught only at build time.

## Test/Build Signals
- Build signal is successful compilation and linking of SX1 board modules that include these declarations.
- Runtime signal is indirect: any board helper using these constants should manipulate the intended Sofia register bits.
