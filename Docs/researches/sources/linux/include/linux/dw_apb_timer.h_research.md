# Research: sources/linux/include/linux/dw_apb_timer.h

## Purpose
This header declares shared structures and registration APIs for Synopsys DesignWare APB timers used as clock event and clocksource devices.

## Important APIs/data structures
- `APBTMRS_REG_SIZE` defines the timer register block size.
- `struct dw_apb_timer` stores MMIO base, frequency, and IRQ.
- `struct dw_apb_clock_event_device` embeds `clock_event_device`, a timer, and optional end-of-interrupt callback.
- `struct dw_apb_clocksource` embeds a timer and `clocksource`.
- APIs initialize/register clock events and clocksources, start a clocksource, and read its counter.

## Control flow
Platform timer code initializes a clock event device or clocksource with MMIO base, IRQ/frequency/rating/name, registers it with the kernel timekeeping framework, starts clocksources, and reads counter values through `dw_apb_clocksource_read()`.

## Dependencies
The header depends on clockchips, clocksources, interrupt types, and `void __iomem` MMIO pointers.

## Integration points
It integrates DesignWare APB timer hardware with Linux clock event scheduling and clocksource timekeeping.

## Risks
Incorrect frequency, base address, IRQ, or EOI callback can break timekeeping or interrupt delivery. The register size constant must match hardware mapping expectations.

## Test/build signals
Build coverage comes from APB timer platform drivers. Runtime signals include registered clocksource/clockevent devices, ticking interrupts, monotonic counter reads, and no timer IRQ storms.
