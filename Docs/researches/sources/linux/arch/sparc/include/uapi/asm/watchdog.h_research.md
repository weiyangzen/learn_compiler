# Research: sources/linux/arch/sparc/include/uapi/asm/watchdog.h

## Purpose
Defines SPARC64 watchdog ioctl commands and status bits.

## Important APIs/Data Structures
- Ioctls `WIOCSTART`, `WIOCSTOP`, and `WIOCGSTAT` control or query the timer.
- Status bits `WD_FREERUN`, `WD_EXPIRED`, `WD_RUNNING`, `WD_STOPPED`, and `WD_SERVICED` describe the timer state.

## Control Flow
Userspace issues simple watchdog ioctls and interprets the returned status bitmask.

## Dependencies
Depends on `<linux/watchdog.h>` for the base ioctl class.

## Integration Points
Paired with SPARC watchdog driver implementations and monitoring utilities.

## Risks
Small but ABI-stable interface. Status-bit interpretation must stay consistent with the hardware driver implementation.

## Test/Build Signals
Build signal is exported-header compilation and matching driver ioctl support.
