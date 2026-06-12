# Research: sources/linux/arch/sparc/kernel/time_32.c

## Purpose
This file implements 32-bit SPARC timekeeping and RTC initialization. It wires machine-specific timer callbacks into generic clocksource/clockevent infrastructure, exposes profiling-PC logic, handles the shared L10 timer interrupt, registers per-CPU L14 clockevents on SMP, and probes Mostek RTC hardware through OF/platform devices.

## Important APIs/data structures
- Clocksource state: `timer_cs_lock`, `timer_cs_internal_counter`, `timer_cs`, `master_l10_counter`.
- Clockevent state: `timer_ce`, `timer_ce_enabled`, per-CPU `sparc32_clockevent`.
- IRQ path: `timer_interrupt()`.
- Setup helpers: `setup_timer_ce()`, `setup_timer_cs()`, `register_percpu_ce()`, `sbus_time_init()`, `time_init()`, `sparc32_late_time_init()`.
- RTC support: `rtc_lock`, `m48t59_data`, `m48t59_rtc`, `clock_probe()`, `clock_driver`, `clock_init()`.
- Profiling helper: `profile_pc(struct pt_regs *regs)`.

## Control flow
- `time_init()` resets `sparc_config.features`, installs `sparc32_late_time_init` as the late hook, and selects PCI or SBUS timer initialization.
- On SBUS systems, `sbus_time_init()` assigns the cycle-offset callback and invokes the machine-specific `sparc_config.init_timers()` supplied by Sun4m/Sun4d code.
- `timer_interrupt()` clears the clock IRQ, increments the internal clocksource epoch counter under a seqlock if enabled, and invokes the global boot CPU clockevent handler if registered.
- `setup_timer_ce()` registers a periodic clockevent driven from the shared L10 timer on non-SMP or platforms exposing that feature.
- `setup_timer_cs()` enables and registers a continuous clocksource based on the machine timer hardware.
- On SMP, `register_percpu_ce()` initializes a per-CPU clockevent that programs profile IRQ timers via `sparc_config.load_profile_irq()`.
- RTC initialization happens through an `fs_initcall`: an OF-matched platform driver maps Mostek RTC resources and registers an `rtc-m48t59` platform device.

## Dependencies
- Generic Linux clocksource/clockevent, RTC, OF, and platform-device subsystems.
- SPARC machine callback table `sparc_config`, populated by platform IRQ/timer code.
- Architecture helpers for profiling, IRQ-reg tracking, and PROM/platform discovery.

## Integration points
- Consumes timer callbacks from `sun4m_irq.c`, `sun4d_irq.c`, or PCI timer setup.
- Exports `rtc_lock` and `profile_pc` for broader SPARC/time/profiling consumers.
- Registers per-CPU clockevent devices during secondary CPU online in `smp_32.c`.

## Risks
- Split responsibility between machine timer init and generic time code means feature bits in `sparc_config` must be set consistently.
- The shared clocksource counter depends on the seqlock protocol and correct interrupt acknowledgment ordering.
- RTC probing assumes particular OF `model` strings and address property presence.

## Test/build signals
- Runtime validation includes a working periodic tick or oneshot profile IRQ, monotonic clocksource reads, correct profiling PCs, and visible RTC device registration.
- Build signals include optional SMP per-CPU clockevent compilation and `fs_initcall(clock_init)`.
- Timer IRQ registration failures are explicitly logged.
