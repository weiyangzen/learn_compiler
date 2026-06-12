# Research: sources/linux/include/linux/ssb/ssb_driver_extif.h

## Purpose
This header defines the SSB External Interface core register map and helper APIs for external memory, PCMCIA, flash, UART, GPIO, timing, clock control, and watchdog operations.

## Important APIs/Data Structures
Important definitions include PCMCIA/flash/config base macros, GPIO register helpers, external-interface register offsets, timing masks, and watchdog limits. The main structure is `ssb_extif`. APIs include `ssb_extif_available()`, clock control, timing initialization, `ssb_extif_watchdog_timer_set()`, GPIO input/output/enable/polarity/intmask helpers, and serial initialization.

## Control Flow
When the extif core is present, callers use `ssb_extif_available()` and then program timing, clocks, watchdog, GPIO, or serial state through helper functions. If `CONFIG_SSB_DRIVER_EXTIF` is disabled, the header supplies safe stubs that report unavailable or return neutral values.

## Dependencies
It depends on SSB core device access, serial-port structures, fixed-width types, and the `CONFIG_SSB_DRIVER_EXTIF` option.

## Integration Points
Extif support integrates embedded SSB boards with external flash/PCMCIA-style address spaces, simple GPIO, watchdog, and UART initialization.

## Risks
Risks include invalid GPIO index calculations, incorrect external bus timing, watchdog tick overflow, and silently compiling to stubs when the extif driver option is disabled.

## Test/Build Signals
Signals include builds with and without `CONFIG_SSB_DRIVER_EXTIF`, hardware tests for external flash/PCMCIA timing, GPIO reads/writes, watchdog programming, and serial-port discovery.
