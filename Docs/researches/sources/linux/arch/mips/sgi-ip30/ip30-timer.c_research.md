# Research: sources/linux/arch/mips/sgi-ip30/ip30-timer.c

## Purpose
Registers the IP30 HEART counter as clocksource and sched_clock backing. The implementation is organized around entry points like `ip30_heart_counter_read`, `ip30_heart_read_sched_clock`, `ip30_heart_clocksource_init`, `plat_time_init`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `ip30_heart_counter_read`, `ip30_heart_read_sched_clock`, `ip30_heart_clocksource_init`, `plat_time_init`. important local structures include `clocksource`.

## Control Flow
Generic MIPS hook functions present here include `plat_time_init`. Boot-time initialization configures a clocksource or clockevent device, while the steady-state path is the timer interrupt or counter read callback used by the scheduler and timekeeping core.

## Dependencies
Direct dependencies include `linux/clocksource.h`, `linux/cpumask.h`, `linux/init.h`, `linux/kernel.h`, `linux/percpu.h`, `linux/sched_clock.h`, `asm/time.h`, `asm/cevt-r4k.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `plat_time_init`.

## Risks
Timer code is correctness-critical because wrong frequencies, acknowledge sequences, or event programming destabilize scheduling and timekeeping globally.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/clocksource.h`, `linux/cpumask.h`, `linux/init.h`, `linux/kernel.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
