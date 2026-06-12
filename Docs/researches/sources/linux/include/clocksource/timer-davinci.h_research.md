# Research: sources/linux/include/clocksource/timer-davinci.h

## Purpose
Defines platform configuration for TI DaVinci timers and exposes the timer registration helper.

## Important APIs/Data Structures
Important macros/constants include `__TIMER_DAVINCI_H__`. Important data structures/types include `davinci_timer_cfg`. Important callable APIs include `davinci_timer_register`.

## Control Flow
Board or platform code fills `davinci_timer_cfg` with register resource, IRQs, compare behavior, and timer64 mode before calling `davinci_timer_register()`.

## Dependencies
Direct includes are `linux/clk.h`, `linux/ioport.h`.

## Integration Points
Used by DaVinci clocksource/clockevent setup code with Linux clock and resource APIs.

## Risks
Timer64 mode, compare IRQ selection, and resource ranges must match the SoC, otherwise clockevents or watchdog-like timer behavior can fail early in boot.

## Test/Build Signals
DaVinci platform builds, early timer registration logs, and functioning periodic/oneshot clockevents are the main signals.
