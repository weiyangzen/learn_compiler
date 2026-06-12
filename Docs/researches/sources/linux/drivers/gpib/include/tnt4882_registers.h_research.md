# Research: sources/linux/drivers/gpib/include/tnt4882_registers.h

## Purpose
This header defines NI TNT4882/Turbo-488 register offsets, status bits, command bits, and auxiliary-register constants.

## Important APIs/data structures
Register enums cover TNT FIFO/transfer registers such as `CFG`, `CMDR`, `FIFOA`, `FIFOB`, `STS1`, `STS2`, `ISR0`, `ISR3`, `BCR`, and page-in offset. Bit enums define bus control/status lines, configuration transfer direction/FIFO/carry-cycle modes, command register operations such as `GO`, `STOP`, `RESET_FIFO`, and resets, handshake selection, interrupt masks/status, key register T1 timing, DMA/transfer status, FIFO empty/full flags, TNT auxiliary commands, and AUXG/AUXI/SASR bits.

## Control flow
There is no executable flow. TNT-capable drivers use these constants when switching between 9914/7210 modes, configuring FIFOs, starting/stopping transfers, and interpreting interrupts.

## Dependencies
The file is standalone with an include guard.

## Integration points
The listed files do not directly implement a TNT driver, but this shared include supports GPIB drivers that target TNT4882-compatible controllers and may be included alongside NEC7210/TMS9914 infrastructure.

## Risks
The header defines names that overlap with other controller headers, including `AUXCR`, `IMR0`, `ISR0`, and `BSR`, so combined inclusion must be managed carefully. Hardware variants such as TNT5004 may differ despite sharing most constants.

## Test/build signals
Compile validation requires TNT-capable drivers to include this header without symbol conflicts. Runtime validation would include FIFO start/stop, transfer completion interrupts, mode switching, bus status reads, and T1 timing control.
