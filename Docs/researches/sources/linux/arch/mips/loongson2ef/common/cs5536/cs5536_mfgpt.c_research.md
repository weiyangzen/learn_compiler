# Research: sources/linux/arch/mips/loongson2ef/common/cs5536/cs5536_mfgpt.c

## Purpose
- Implements the CS5536 MFGPT timer as both a clock-event device and, on UP systems, a clocksource.

## Important APIs/Data Structures
- Exported control helpers are `disable_mfgpt0_counter()` and `enable_mfgpt0_counter()`.
- Clock-event callbacks are `mfgpt_timer_set_periodic()` and `mfgpt_timer_shutdown()` on the `mfgpt_clockevent` object.
- `setup_mfgpt0_timer()` wires the interrupt and registers the clock event, while `init_mfgpt_clocksource()` optionally registers `clocksource_mfgpt`.

## Control Flow
- Periodic mode programs comparator 2, resets the counter, and starts the hardware under `mfgpt_lock`.
- The interrupt handler refreshes the variable MFGPT base address from MSRs, acknowledges the timer, and forwards control to the clock-event handler.
- `setup_mfgpt0_timer()` configures event timing limits, routes the timer through the DIVIL/PIC interrupt mapper, reads the MMIO base, registers the clock-event device, and requests the IRQ.
- The clocksource path emulates a free-running counter by combining `jiffies` with the current hardware count while smoothing underflow races.

## Dependencies
- Depends on CS5536 MFGPT register macros, generic clockchips/clocksource infrastructure, and `num_possible_cpus()` to avoid enabling the clocksource on SMP.

## Integration Points
- Provides the external timer option selected by `CONFIG_CS5536_MFGPT`, which is also noted in Kconfig as a prerequisite for some CPU frequency use cases.

## Risks
- Timer and interrupt routing bugs here distort system time or hang the system if interrupts cannot be acknowledged.
- The file explicitly documents that MFGPT does not scale to SMP for clocksource use, so enabling it more broadly would be incorrect.

## Test/Build Signals
- Signals include successful IRQ registration, working periodic ticks, and successful clocksource registration on single-CPU systems.
- There are no self-tests; system time stability is the real validation.
