# Research: sources/linux/drivers/soc/atmel/soc.h

## Purpose
Defines AT91 SoC identification table structures, construction macro, initialization prototype, and known CIDR/EXID match constants.

## Important APIs/data structures
`struct at91_soc` contains CIDR match/mask, version mask, EXID match, name, and family. `AT91_SOC()` initializes table entries. The header declares `at91_soc_init()` and enumerates many AT91/SAM/SAMA CIDR and EXID constants.

## Control flow
The header does not execute code; it supplies the constants and table schema consumed by `soc.c` during boot-time SoC detection.

## Dependencies
Depends on `linux/sys_soc.h` for `struct soc_device` declaration and Linux integer types/macros from included kernel headers.

## Integration points
Included by `soc.c`. Additional AT91 family detection support is added by extending constants and table entries using this header contract.

## Risks
Incorrect numeric constants directly cause SoC misidentification. Because the table macro takes masks and matches positionally, argument mixups can compile cleanly but change detection behavior.

## Test/build signals
Build signal is successful compilation of `soc.c`. Runtime signal is correct SoC bus identity on hardware spanning the listed CIDR/EXID variants.
