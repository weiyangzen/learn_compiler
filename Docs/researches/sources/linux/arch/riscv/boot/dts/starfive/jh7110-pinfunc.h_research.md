# Research: sources/linux/arch/riscv/boot/dts/starfive/jh7110-pinfunc.h

## Purpose
This header defines pinmux encoding macros and enumerated signal IDs for the StarFive JH7110 pin controller bindings.

## Important APIs/data structures
The key macros are `GPIOMUX(n, dout, doen, din)` and `PINMUX(n, func)`, which pack pin number, function, output source, output-enable source, and optional input source into a single integer. The file then enumerates large sets of `GPOUT_*`, `GPOEN_*`, and `GPI_*` constants describing available muxable signals for the system and always-on I/O domains.

## Control flow
There is no runtime flow. DTS files use the macros and signal constants to build encoded pin configuration cells consumed later by the pinctrl driver.

## Dependencies
It depends on device-tree preprocessing and on the StarFive pinctrl driver interpreting the bit layout exactly as documented in the header comment.

## Integration points
Board DTS files include this header for symbolic pin configuration. The StarFive pin controller driver is the runtime consumer of the packed values.

## Risks
This is effectively a hardware ABI. Any change to the packing macros or numeric signal assignments can silently corrupt pin configuration. The file is also large enough that omissions or duplicates are possible during maintenance.

## Test/build signals
Signals include DTS compilation success and runtime validation that UART, SPI, SDIO, I2C, audio, and GPIO pins route to the intended functions on JH7110 boards.
