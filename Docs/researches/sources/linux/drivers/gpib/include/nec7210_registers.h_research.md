# Research: sources/linux/drivers/gpib/include/nec7210_registers.h

## Purpose
This header defines NEC7210-compatible chipset IDs, register numbers, bit masks, and auxiliary commands.

## Important APIs/data structures
`enum nec7210_chipset` identifies original NEC7210 and compatible variants such as TNT4882, NAT4882, CB7210, IOT7210, IGPIB7210, and TNT5004. Register enums define write registers `CDOR`, `IMR1`, `IMR2`, `SPMR`, `ADMR`, `AUXMR`, `ADR`, `EOSR` and read registers `DIR`, `ISR1`, `ISR2`, `SPSR`, `ADSR`, `CPTR`, `ADR0`, `ADR1`. Bit enums cover interrupt status/mask, serial poll, address status/mode, address registers, auxiliary registers, parallel poll, and auxiliary commands.

## Control flow
There is no executable control flow. `nec7210.c` reads/writes these symbolic registers to implement controller operations and interrupt handling.

## Dependencies
The header is standalone and protected by an include guard.

## Integration points
`nec7210.h` includes this file, making the register definitions available to all NEC7210-compatible board drivers. INES acceleration code also uses these register numbers and bits directly for FIFO and handshake setup.

## Risks
Register names such as `AUXMR`, `ADSR`, and bit names overlap with other controller headers, so inclusion order and namespace collisions matter in combined code. Compatibility variants may not implement every bit exactly like the original controller.

## Test/build signals
Compilation of `nec7210.c` and INES sources validates symbol availability. Runtime signals include correct interrupt enables in `IMR1`/`IMR2`, correct addressing through `ADR`/`ADMR`, and correct auxiliary command effects for IFC, REN, EOI, standby, and parallel poll.
