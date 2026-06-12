# Research: sources/linux/arch/arm/mach-pxa/udc.h

## Purpose
Acts as a compatibility wrapper for legacy PXA USB-device controller board data.

## Important APIs/Data Structures
- Re-exports `struct pxa2xx_udc_mach_info` from the platform-data header.
- Declares `pxa_set_udc_info()`, the board-registration helper that hands UDC wiring information to the PXA USB-device subsystem.

## Control Flow
No runtime logic is present. Boards include the header and call `pxa_set_udc_info()` during machine initialization.

## Dependencies
Depends entirely on `linux/platform_data/pxa2xx_udc.h`.

## Integration Points
Consumed by legacy PXA machine files that still use static board data instead of DT for USB gadget setup.

## Risks
This is thin, but it preserves an old interface surface. API drift in the underlying platform-data definition would break board files that still include this header.

## Test/Build Signals
Only compile-time coverage exists here; successful board builds and functioning USB gadget registration are the practical signals.
