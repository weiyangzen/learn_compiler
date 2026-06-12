# Research: sources/linux/arch/arm/mach-omap1/board-ams-delta.h

## Purpose
Small board-local contract header that names AMS Delta GPIO lines used by other code paths, especially the board file and attached peripheral logic.

## Important APIs/Data Structures
- Preprocessor constants such as `AMS_DELTA_GPIO_PIN_KEYBRD_DATA`, `AMS_DELTA_GPIO_PIN_MODEM_IRQ`, and `AMS_DELTA_GPIO_PIN_NAND_RB`.
- The definitions are gated by `CONFIG_MACH_AMS_DELTA`, so consumers only see them in the correct board build.

## Control Flow
- No executable flow; the file feeds compile-time pin identities into board initialization and helper code.

## Dependencies
- Depends only on the board Kconfig symbol.
- Used alongside latch and GPIO registration logic in `board-ams-delta.c`.

## Integration Points
- Gives shared or board-specific helper code a stable name for MPUIO/GPIO wiring without hard-coding raw integers in multiple places.
- The pin names line up with the modem, keyboard, smartcard, config, and NAND readiness behaviors described in the main board file.

## Risks
- Because this is just a numeric contract, drift between the header and actual board wiring would silently misroute IRQs or power/control lines.
- The `CONFIG_MACH_AMS_DELTA` guard means accidental reuse from a generic build path will fail at compile time rather than runtime.

## Test/Build Signals
- Build signal is successful compilation of AMS Delta board sources that include this header.
- Runtime validation comes indirectly from the devices that depend on these pins behaving correctly during board probe.
