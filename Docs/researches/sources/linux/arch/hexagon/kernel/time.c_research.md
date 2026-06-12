# Research: sources/linux/arch/hexagon/kernel/time.c

## Purpose
This file implements Hexagon timer, clocksource, and delay support. It connects architecture timer hardware or its VM-exposed register block to Linux clockevents, clocksource, per-CPU timer setup, and calibrated busy-wait loops.

## Important APIs/Data Structures
The local register description is `struct adsp_hw_timer_struct`. Key routines are `timer_get_cycles()`, `set_next_event()`, `broadcast()`, `setup_percpu_clockdev()`, `ipi_timer()`, `timer_interrupt()`, `time_init_deferred()`, `time_init()`, `__delay()`, and `__udelay()`, with the latter two exported.

## Control Flow
Initialization maps timer resources, registers the clocksource and clockevent devices, and sets up per-CPU timer delivery. At runtime the clockevent path programs the next deadline in `set_next_event()`, the hardware IRQ arrives in `timer_interrupt()`, and SMP systems can forward timer work through `broadcast()` and `ipi_timer()`.

## Dependencies
The file depends on generic clockchips, clocksource, interrupt, platform-device, I/O resource, OF address/IRQ, and delay headers. It also relies on Hexagon delay calibration expectations and SMP hooks when timer broadcast is needed.

## Integration Points
It integrates with device-tree setup from `setup.c`, with cross-CPU timer routing in `smp.c`, and with generic kernel timekeeping through the registered clocksource and clockevent objects. Exported delay routines support other architecture code that needs calibrated busy waits.

## Risks
Timer bugs degrade the entire kernel because they affect scheduling, timekeeping, and delays simultaneously. The combination of per-CPU setup, interrupt routing, and deferred initialization makes ordering mistakes or wrong register programming particularly risky.

## Test/Build Signals
Compile coverage is unconditional. Runtime signals include advancing jiffies, correct timer interrupts, stable delays, working SMP timer broadcast, and coherent clocksource reads under load.
