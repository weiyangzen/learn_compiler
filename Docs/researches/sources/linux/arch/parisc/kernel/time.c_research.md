# Research: sources/linux/arch/parisc/kernel/time.c

## Purpose
Provides PARISC timer interrupt handling, per-CPU clockevent registration, sched_clock/clocksource setup, and generic PDC-backed RTC support.

## Important APIs/Data Structures
- Functions: `parisc_event_handler()`, `parisc_timer_next_event()`, `timer_interrupt()`, `parisc_set_state_oneshot()`, `parisc_set_state_periodic()`, `parisc_set_state_shutdown()`, `parisc_clockevent_init()`, `parisc_find_64bit_counter()`, `profile_pc()`, `rtc_generic_get_time()`, `rtc_generic_set_time()`, `rtc_init()`, `read_persistent_clock64()`, `read_cr16_sched_clock()`, `read_cr16()`, `time_init()`.
- Key data structures: `struct clock_event_device`, `struct pdc_tod`, `struct platform_device`.

## Control Flow
The implementation is organized around parisc_event_handler, parisc_timer_next_event, timer_interrupt, parisc_set_state_oneshot, parisc_set_state_periodic, parisc_set_state_shutdown. Callers enter through those helpers, which then dispatch through local switch/loop logic and architecture-specific kernel APIs rather than maintaining large local object state.

## Dependencies
- Direct header dependencies include `<linux/clockchips.h>`, `<linux/delay.h>`, `<linux/export.h>`, `<linux/init.h>`, `<linux/interrupt.h>`, `<linux/kernel.h>`, `<linux/sched_clock.h>`, `<linux/spinlock.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Exports symbols to the wider kernel: `profile_pc`.
- Registers initialization hooks through `device_initcall(rtc_init)`.
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- RTC set-time support still notes a 32-bit firmware seconds limitation, so far-future timestamps depend on firmware constraints.
- Clock quality depends entirely on the accuracy of CR16 frequency reporting from firmware.
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.

## Test/Build Signals
- Build/runtime hook signal: `device_initcall(rtc_init)` is present in the source.
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
