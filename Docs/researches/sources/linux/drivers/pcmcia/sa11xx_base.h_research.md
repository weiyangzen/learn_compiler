# Research: sources/linux/drivers/pcmcia/sa11xx_base.h

## Purpose
Defines SA11xx MECR field helpers and timing conversion functions for the SA11xx PCMCIA base driver.

## Important APIs/data structures
Macros set and get MECR `BSIO`, `BSA`, `BSM`, and `FAST` fields per socket. Inline functions `sa1100_pcmcia_mecr_bs()` and `sa1100_pcmcia_cmd_time()` convert between nanosecond access timing and MECR bus-size values. Function prototypes expose SA11xx add, ops, and probe helpers.

## Control flow
No independent runtime flow exists. The macros are used by `sa11xx_base.c` when programming or reporting socket timings.

## Dependencies
Requires SA11xx hardware register definitions from including files and common PCMCIA types from `soc_common.h`.

## Integration points
Board files include this header when calling SA11xx probe/add functions or when supplying custom timing callbacks compatible with the MECR formulas.

## Risks
Macro arguments modify `mecr` in place and depend on socket numbers 0/1. The inline timing calculation assumes the SA1100/SA1110 developer manual formula and can underflow if nonsensical timing/clock inputs are passed.

## Test/build signals
Compile success of `sa11xx_base.c` validates macro usage. Runtime validation comes from sane `/sys/.../status` timing output and stable card access at configured clock rates.
