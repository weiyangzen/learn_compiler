# Research: sources/linux/include/soc/arc/timers.h

## Purpose
Defines ARC timer auxiliary register numbers, control bits, maximum counter value, and the timer build-configuration register layout. It is a small hardware description header for ARC timer users.

## Important APIs/Data Structures
The header exposes `ARC_REG_TIMER0_*`, `ARC_REG_TIMER1_*`, control bits `ARC_TIMER_CTRL_IE` and `ARC_TIMER_CTRL_NH`, `ARC_TIMERN_MAX`, `ARC_REG_TIMERS_BCR`, and `struct bcr_timer`. The bitfield structure reports timer0, timer1, RTC, RTSC, and version capabilities with endian-aware field order.

## Control Flow
Timer code reads the timer BCR to discover available counters, programs count and limit registers, and sets control bits to enable interrupts and optional not-halted counting. The header itself contains no functions; it supplies register constants for callers using ARC auxiliary register accessors.

## Dependencies
Includes `<soc/arc/arc_aux.h>` for access helper availability and depends on `CONFIG_CPU_BIG_ENDIAN` for BCR bitfield layout.

## Integration Points
Integrated by ARC clocksource, clockevent, and platform timer code that configures timer0/timer1 via auxiliary registers. It pairs with `arc_aux.h` for actual reads and writes.

## Risks
Wrong control-bit use can miss timer interrupts or count while the CPU is halted unexpectedly. The BCR structure must remain exactly aligned with hardware bit positions, and non-ARC builds should not infer real timer capabilities from stubbed reads.

## Test/Build Signals
Build signals are ARC timer users compiling with this header. Runtime signals include detected timer capabilities, periodic or one-shot interrupts firing from the programmed limit, and stable behavior across halt/debug scenarios when `ARC_TIMER_CTRL_NH` is selected.
