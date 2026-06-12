# Research: sources/linux/arch/x86/platform/uv/uv_time.c

## Purpose
This file implements UV real-time clock integration as both a clocksource and an optional clockevent facility using per-blade timer bookkeeping and UV hub interrupt comparators.

## Important APIs/Data Structures
- `clocksource_uv` and `clock_event_device_uv` define the exposed timekeeping devices.
- `struct uv_rtc_timer_head` stores per-blade pending expiration state and locking.
- `uv_rtc_allocate_timers()` allocates per-blade timer heads; `uv_rtc_deallocate_timers()` frees them.
- `uv_rtc_set_timer()`, `uv_rtc_unset_timer()`, and `uv_rtc_find_next_timer()` manage per-CPU expiry ordering on each blade.
- `uv_rtc_interrupt()` is the platform IPI callback used to dispatch clock events.

## Control Flow
- `uv_rtc_setup_clock()` runs at `arch_initcall`, rejects non-UV systems, registers the clocksource, and optionally continues to clockevent setup if enabled by boot parameter and no conflicting callback exists.
- For clockevents, it allocates timer state, installs `uv_rtc_interrupt` as the platform IPI callback, computes device mult/delta values, and registers per-CPU clockevent devices on each CPU.
- Timer programming either directly arms the blade comparator for the earliest expiry or records later expirations for later selection.

## Dependencies
- Depends on UV hub MMR access, BIOS-provided RTC frequency (`sn_rtc_cycles_per_second`), APIC/CPU topology helpers, and the generic clocksource/clockevents subsystems.

## Integration Points
- Provides UV systems with a native clocksource and optional event source tied into standard Linux timekeeping interfaces.

## Risks
- Comparator programming and next-expiry selection are shared at blade scope; ordering bugs can starve or misfire timers.
- Boot parameter `uvrtcevt` changes behavior materially and requires no conflicting `x86_platform_ipi_callback`.

## Test/Build Signals
- Built with `CONFIG_X86_UV`.
- Runtime logs announce clocksource registration and whether clockevents were successfully registered.
