# Research: sources/linux/include/linux/amba/kmi.h

## Purpose
This header defines register offsets and bit masks for the ARM PrimeCell PL050 keyboard/mouse interface.

## Important APIs/Data Structures
It defines KMI control, status, data, clock divisor, interrupt register offsets, bit meanings for enable/interrupt/line control/status, and `KMI_SIZE`.

## Control Flow
The PL050 driver programs `KMICR` to enable the interface and interrupts, uses `KMISTAT` to inspect transmit/receive state and line levels, reads/writes `KMIDATA`, configures `KMICLKDIV`, and handles `KMIIR` interrupt flags.

## Dependencies
The macros assume `KMI_BASE` is defined by the including driver or platform context.

## Integration Points
AMBA KMI input drivers use this register map for PS/2 keyboard and mouse ports.

## Risks
Because offsets are expressed relative to `KMI_BASE`, missing or wrong base definitions generate incorrect register addresses. Clock divisor calculation must match the reference clock.

## Test/Build Signals
Signals include PL050 driver build, keyboard/mouse input events, interrupt delivery, and correct clock divisor programming.
