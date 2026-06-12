# Research: sources/linux/arch/m68k/apollo/apollo.h

## Purpose
Declares the Apollo IRQ initialization entry point shared across local source files.

## Important APIs/Data Structures
Declares `void dn_init_IRQ(void);`.

## Control Flow
There is no runtime logic in the header.

## Dependencies
None beyond standard C compilation.

## Integration Points
Used by `config.c` to install the Apollo machine IRQ hook and by `dn_ints.c` as the implementation source.

## Risks
Minimal; only declaration drift matters.

## Test/Build Signals
Compile-time consistency between `config.c` and `dn_ints.c` is the signal.
