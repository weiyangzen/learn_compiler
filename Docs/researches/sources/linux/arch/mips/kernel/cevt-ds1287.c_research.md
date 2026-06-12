# Research: sources/linux/arch/mips/kernel/cevt-ds1287.c

## Purpose
Implements a periodic-only clockevent backend using the DS1287 RTC periodic interrupt facility.

## Important APIs/Data Structures
Important functions are `ds1287_timer_state`, `ds1287_set_base_clock`, `ds1287_shutdown`, `ds1287_set_periodic`, `ds1287_interrupt`, and `ds1287_clockevent_init`, with a single global `ds1287_clockevent` descriptor.

## Control Flow
The code programs the RTC periodic rate, exposes a periodic clockevent device, enables or disables periodic interrupts by toggling `RTC_PIE` in register B, and acknowledges each interrupt by reading register C before calling the event handler.

## Dependencies
Depends on the generic clockevents and IRQ frameworks plus MC146818/DS1287 RTC access helpers and the shared `rtc_lock`.

## Integration Points
Integrated on MIPS platforms whose timekeeping bootstrap uses the DS1287. It pairs naturally with code that may also use the RTC tick to calibrate other counters.

## Risks
This backend does not support one-shot mode and returns `-EINVAL` for `set_next_event`. Systems assuming high-resolution or oneshot operation must not bind to it accidentally.

## Test/Build Signals
Build signal is inclusion under `CONFIG_CEVT_DS1287`. Runtime confidence comes from periodic interrupt delivery at the chosen RTC rate and correct scheduler tick behavior on RTC-backed systems.
