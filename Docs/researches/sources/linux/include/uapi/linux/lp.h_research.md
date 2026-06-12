# Research: sources/linux/include/uapi/linux/lp.h

## Purpose
This header defines the legacy parallel-port line printer (`lp`) userspace ABI, including ioctl commands, status bits, timeout defaults, and compatibility aliases.

## Important APIs/data structures
- `LPCHAR`, `LPTIME`, `LPABORT`, `LPSETIRQ`, `LPGETIRQ`, `LPWAIT`, `LPCAREFUL`, `LPABORTOPEN`, `LPGETSTATUS`, `LPRESET`, `LPGETSTATS`, `LPGETFLAGS`, and related constants define ioctl numbers.
- Status bits include error, select, paper-out, acknowledge, and busy line states.
- Mode and flag bits include interrupt/polled operation, abort behavior, careful checking, abort-on-open, and no-reverse mode.
- Timing constants define default character and wait behavior.

## Control flow
Userspace opens an lp device, configures timing/interrupt/error behavior through ioctls, writes print data, and can query printer status or driver flags. Status bit interpretation follows the parallel-port electrical signal mapping exposed here.

## Dependencies
This header is largely standalone and uses raw ioctl numbers rather than `_IO*` macros for the historic lp ABI.

## Integration points
It integrates with the parport/lp kernel driver, legacy printing tools, and status-monitoring utilities.

## Risks
The ABI is legacy and hardware-specific. Status bits are low-level and can be inverted or timing-sensitive depending on adapter/printer behavior. Raw ioctl numbers cannot change. Applications should not assume modern printer stacks use this interface.

## Test/build signals
Signals include UAPI compile checks, ioctl number regression tests, lp/parport driver tests where hardware or emulation is available, and status-bit readback tests.
