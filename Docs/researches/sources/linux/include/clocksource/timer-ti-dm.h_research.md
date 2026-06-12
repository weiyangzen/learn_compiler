# Research: sources/linux/include/clocksource/timer-ti-dm.h

## Purpose
Defines TI OMAP dual-mode timer public constants, feature flags, register offsets, write-pending bits, and the opaque timer handle.

## Important APIs/Data Structures
Important macros/constants include `__CLOCKSOURCE_DMTIMER_H`, `OMAP_TIMER_SRC_SYS_CLK`, `OMAP_TIMER_SRC_32_KHZ`, `OMAP_TIMER_SRC_EXT_CLK`, `OMAP_TIMER_INT_CAPTURE`, `OMAP_TIMER_INT_OVERFLOW`, `OMAP_TIMER_INT_MATCH`, `OMAP_TIMER_TRIGGER_NONE`, `OMAP_TIMER_TRIGGER_OVERFLOW`, `OMAP_TIMER_TRIGGER_OVERFLOW_AND_COMPARE`, `OMAP_TIMER_SECURE`, `OMAP_TIMER_ALWON`, `OMAP_TIMER_HAS_PWM`, `OMAP_TIMER_NEEDS_RESET`. Important data structures/types include `omap_dm_timer`. Important callable APIs include `omap_dm_timer_modify_idlect_mask`.

## Control Flow
Driver code uses the source/trigger/interrupt constants and revision-specific offsets to configure timers, waits on write-pending bits for posted writes, and uses feature flags for secure, always-on, PWM, reset, and DSP IRQ capabilities.

## Dependencies
Direct includes are `linux/delay.h`, `linux/io.h`, `linux/platform_device.h`.

## Integration Points
Used by OMAP/TI clocksource, clockevent, PWM, and platform timer code.

## Risks
This file encodes hardware register layout. Wrong offsets or posted-write handling can hang MMIO accesses or stop timer interrupts.

## Test/Build Signals
OMAP/TI builds, boot-time clocksource registration, PWM users, CPU idle/resume, and timer interrupt reliability are the key signals.
