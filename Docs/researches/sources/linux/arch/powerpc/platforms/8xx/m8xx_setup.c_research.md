# Research: sources/linux/arch/powerpc/platforms/8xx/m8xx_setup.c

## Purpose
`sources/linux/arch/powerpc/platforms/8xx/m8xx_setup.c` provides the fundamental timer, RTC, and restart support for 8xx platforms. It calibrates the decrementer from device-tree clock data, programs timebase/RTC registers, exposes RTC getters and setters, and provides the low-level restart path used by machine descriptors.

## Important APIs/Data Structures
Key entry points are `timebase_interrupt`, `get_freq`, `mpc8xx_calibrate_decr`, `mpc8xx_set_rtc_time`, `mpc8xx_get_rtc_time`, `mpc8xx_restart`. Important local data structures include `device_node`, `rtc_time`. Direct header coupling is visible through includes such as `linux/kernel.h`, `linux/interrupt.h`, `linux/init.h`, `linux/time.h`, `linux/rtc.h`, `linux/fsl_devices.h`, `linux/of.h`, `linux/of_irq.h`, ....

## Control Flow
Boot flow starts with `mpc8xx_calibrate_decr()`, which derives CPU/timebase frequency from the CPU node, unlocks timer-protected registers, enables the RTC and timebase, and requests the timer IRQ. Later runtime calls use `mpc8xx_get_rtc_time()` and `mpc8xx_set_rtc_time()`, while restart routes through `mpc8xx_restart()`.

## Dependencies
Compile-time dependencies include `linux/kernel.h`, `linux/interrupt.h`, `linux/init.h`, `linux/time.h`, `linux/rtc.h`, `linux/fsl_devices.h`, `linux/of.h`, `linux/of_irq.h`, `asm/io.h`, `asm/8xx_immap.h`, ....

## Integration Points
Integration is visible through init hooks  and exported interfaces .

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
