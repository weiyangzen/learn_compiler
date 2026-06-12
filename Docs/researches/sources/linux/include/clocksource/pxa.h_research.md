# Research: sources/linux/include/clocksource/pxa.h

## Purpose
Declares the non-device-tree PXA timer initialization entry point.

## Important APIs/Data Structures
Important macros/constants include `_CLOCKSOURCE_PXA_H`. Important callable APIs include `pxa_timer_nodt_init`.

## Control Flow
`pxa_timer_nodt_init()` is called by platform setup with an IRQ and mapped base address; the implementation registers the clocksource/clockevent elsewhere.

## Dependencies
No direct includes are required; the file is intentionally minimal and depends mainly on include order and guard semantics.

## Integration Points
Used by legacy PXA board code that cannot describe the timer through DT.

## Risks
The contract assumes the caller passes a valid MMIO base and interrupt line before timekeeping starts.

## Test/Build Signals
Legacy PXA builds and early boot timer tick/clocksource logs are the validation points.
