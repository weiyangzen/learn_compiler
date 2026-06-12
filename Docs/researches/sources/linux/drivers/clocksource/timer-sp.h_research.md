# Research: sources/linux/drivers/clocksource/timer-sp.h

## Purpose
This header defines the register layout abstractions used by SP804-family timer drivers across ARM reference platforms and the Hisilicon 64-bit variant.

## Important APIs/Data Structures
`struct sp804_timer` describes register offsets, timer-base offsets, and width for a hardware family; `struct sp804_clkevt` stores resolved MMIO pointers plus reload/width metadata for one timer instance.

## Control Flow
The header has no runtime flow, but it supplies the symbolic register layout that `timer-sp804.c` uses to convert one mapped base into per-timer clocksource and clockevent views.

## Dependencies
It is consumed by SP804-family drivers and by Integrator code that reuses the same timer register conventions.

## Integration Points
The abstractions let `timer-sp804.c` handle ARM SP804, Hisilicon's widened variant, and Integrator CP initialization paths from one implementation file.

## Risks
If a platform's register layout differs from the encoded offsets or width assumptions, the shared implementation would silently program the wrong registers because the abstraction is purely structural.

## Test/Build Signals
Successful compilation of `timer-sp804.c` and `timer-integrator-ap.c` against this header is the main build signal; runtime behavior depends on the offset tables matching hardware.
