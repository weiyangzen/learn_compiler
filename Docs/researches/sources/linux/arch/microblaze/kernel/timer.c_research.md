# Research: sources/linux/arch/microblaze/kernel/timer.c

## Purpose
Implements the MicroBlaze/Xilinx timer backend for clockevents, clocksource, and timecounter support.

## Important APIs/Data Structures
Uses a dual-timer register block addressed through `timer_baseaddr`, endian-sensitive `read_fn`/`write_fn` function pointers, `clockevent_xilinx_timer`, `clocksource_microblaze`, `xilinx_tc`, and `xilinx_cc`.

## Control Flow
Timer 0 is used for event delivery: helpers stop the timer, load a count, and start it in periodic or oneshot mode. `timer_interrupt()` acks the interrupt and invokes the clockevent handler. `xilinx_clockevent_init()` computes mult/delta limits and registers the clockevent. Timer 1 is used as a free-running clocksource/timecounter: `xilinx_clocksource_init()` registers it, starts it, and initializes the timecounter/cyclecounter pair. `xilinx_timer_init()` validates the OF node, rejects PWM instances, ensures single initialization, discovers the clock and IRQ, selects big-endian or little-endian accessors, and wires up the event/clocksource pieces.

## Dependencies
Depends on common clock framework, OF address/IRQ parsing, generic clockevent/clocksource APIs, and CPU frequency data.

## Integration Points
Invoked through the generic timer probe path from `time_init()` in `setup.c`. Supplies the sched clock, ftrace timecounter, and timer interrupt path.

## Risks
The code assumes a specific dual-timer layout and uses timer 0 and timer 1 for fixed roles. Wrong endianness or incompatible DT properties would break timekeeping.

## Test/Build Signals
Runtime signals include successful clocksource registration, timer interrupts firing, and logged shutdown/periodic transitions. Failure to register the clocksource is reported explicitly.
