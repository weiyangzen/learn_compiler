# Research: sources/linux/arch/mips/include/asm/txx9pio.h

## Purpose
Defines the TXx9 programmable I/O register block and the GPIO init entry point. It gives board code a typed view of the on-chip PIO hardware.

## Important APIs/Data Structures
Callable surface: `txx9_gpio_init`. Key structs: `struct txx9_pio_reg`.

## Control Flow
Declarative in the header; runtime control goes through `txx9_gpio_init()` using the `txx9_pio_reg` MMIO layout.

## Dependencies
Direct dependencies: `linux/types.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by TXx9 SoC setup and GPIO registration code.

## Risks
Register layout mismatches directly corrupt GPIO programming and can break board straps or interrupt pins.

## Test/Build Signals
Extern or inline entry points exposed here include `txx9_gpio_init`.
