# Research: sources/linux/arch/parisc/include/asm/serial.h

## Purpose
Defines the legacy base UART baud constant for PARISC serial support.

## Important APIs/Data Structures
Important macros/constants: `BASE_BAUD`.

## Control Flow
Compile-time constant only; serial drivers derive divisor defaults from it.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Used by low-level serial support and console setup.

## Risks
A wrong constant causes serial consoles to operate at the wrong speed, which hides early boot output.

## Test/Build Signals
Signals are readable serial console output at expected baud rates.
