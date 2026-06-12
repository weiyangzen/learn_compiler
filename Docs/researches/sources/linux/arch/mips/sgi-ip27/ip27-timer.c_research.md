# Research: sources/linux/arch/mips/sgi-ip27/ip27-timer.c

## Purpose
Implements the IP27 hub real-time clocksource and per-CPU clockevent wiring. The implementation is organized around entry points like `rt_next_event`, `hub_rt_counter_handler`, `hub_rt_clock_event_init`, `hub_rt_clock_event_global_init`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `rt_next_event`, `hub_rt_counter_handler`, `hub_rt_clock_event_init`, `hub_rt_clock_event_global_init`, `hub_rt_read`, `hub_rt_read_sched_clock`, `hub_rt_clocksource_init`, `plat_time_init`. important local structures include `clocksource`. notable register or flag macros include `NSEC_PER_CYCLE`, `CYCLES_PER_SEC`.

## Control Flow
Generic MIPS hook functions present here include `plat_time_init`. Boot-time initialization configures a clocksource or clockevent device, while the steady-state path is the timer interrupt or counter read callback used by the scheduler and timekeeping core.

## Dependencies
Direct dependencies include `linux/bcd.h`, `linux/clockchips.h`, `linux/init.h`, `linux/kernel.h`, `linux/sched.h`, `linux/sched_clock.h`, `linux/interrupt.h`, `linux/kernel_stat.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `plat_time_init`.

## Risks
Timer code is correctness-critical because wrong frequencies, acknowledge sequences, or event programming destabilize scheduling and timekeeping globally.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/bcd.h`, `linux/clockchips.h`, `linux/init.h`, `linux/kernel.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
