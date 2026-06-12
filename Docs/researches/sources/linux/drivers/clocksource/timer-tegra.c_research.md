# Research: sources/linux/drivers/clocksource/timer-tegra.c

## Purpose
This file implements early Tegra system timer support for several SoC generations. It provides per-CPU clockevent devices, a 1 MHz clocksource/sched_clock, an optional ARM delay timer, and a suspend-nonstop RTC-backed clocksource for Tegra20.

## Important APIs/Data Structures
- `struct timer_of tegra_to` is a per-CPU `timer_of` wrapper holding the clockevent state, MMIO base, and rate/period metadata.
- `tegra_timer_set_next_event()`, `tegra_timer_set_periodic()`, and `tegra_timer_shutdown()` program the timer's `TIMER_PTV` register.
- `tegra_timer_isr()` acknowledges `TIMER_PCR_INTR_CLR` and dispatches `evt->event_handler(evt)`.
- `tegra_read_sched_clock()` and `clocksource_mmio_init()` expose the free-running 1 MHz microsecond counter.
- `suspend_rtc_clocksource` uses `tegra_rtc_read_ms()` to keep time across suspend.

## Control Flow
- `tegra20_init_timer()` and `tegra210_init_timer()` select ratings and call `tegra_init_timer()`.
- `tegra_init_timer()` initializes the shared timer block with `timer_of_init()`, derives the microsecond divider from the parent clock, programs `TIMERUS_USEC_CFG`, allocates one IRQ per possible CPU, and registers:
  - per-CPU clockevents via `cpuhp_setup_state()`,
  - a MMIO clocksource,
  - `sched_clock`,
  - and the ARM delay timer when enabled.
- CPU hotplug starts/stops local timers through `tegra_timer_setup()` and `tegra_timer_stop()`.
- `tegra20_init_rtc()` separately registers the RTC milliseconds counter as a suspend-capable clocksource.

## Dependencies
- Linux clockevents/clocksource core, `timer-of`, OF address/IRQ helpers, CPU hotplug, per-CPU data, and optional ARM delay-timer support.
- Relies on DT compatibles `nvidia,tegra20-timer`, `nvidia,tegra210-timer`, and `nvidia,tegra20-rtc`.

## Integration Points
- Hooks into early timer bring-up through `TIMER_OF_DECLARE(...)`.
- Interacts with interrupt affinity using `irq_force_affinity()` for per-CPU delivery.
- Uses `clockevents_config_and_register()` limits that match the Tegra hardware's n+1 countdown scheme.

## Risks
- `usec_config` accepts only a fixed list of parent clock rates; unsupported rates fail init with `-EINVAL`.
- IRQ setup is all-or-nothing across CPUs, so one missing mapping tears down all registered timer IRQs.
- RTC read path warns about races with the separate Tegra RTC driver because it reads shadowed time registers directly.

## Test/Build Signals
- Early-boot registration is source-level only via `TIMER_OF_DECLARE`, not a loadable module path.
- Error logging covers IRQ mapping, clocksource registration, and CPU hotplug setup failures.
- `CONFIG_ARM` gates delay-timer registration, so ARM builds exercise slightly more functionality than non-ARM ones.
