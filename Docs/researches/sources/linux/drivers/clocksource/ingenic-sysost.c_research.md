# Research: sources/linux/drivers/clocksource/ingenic-sysost.c

## Purpose
- Implements the Ingenic XBurst SYSOST block as a combined clock provider, free-running clocksource, sched_clock source, and per-CPU one-shot clockevent.
- Splits the hardware into two logical channels: OST1 for interrupts and OST2 for the global counter.

## Important APIs and Data Structures
- `struct ingenic_ost` owns the MMIO base, parent clock, derived clocks, `clock_event_device`, `clocksource`, and OF clock-provider state.
- `struct ingenic_ost_clk_info` and `struct ingenic_ost_clk` describe the exported derived clocks and their prescaler control bits.
- Key APIs are `clk_hw_register()`, `of_clk_add_hw_provider()`, `clocksource_register_hz()`, `clockevents_config_and_register()`, and `sched_clock_register()`.

## Control Flow
- `ingenic_ost_init()` calls `ingenic_ost_probe()` first to map registers, enable the master clock, register per-channel child clocks, and publish the OF clock provider.
- After clearing `OF_POPULATED`, it initializes the global timer path with `ingenic_ost_global_timer_init()` and then the interrupting per-CPU timer path with `ingenic_ost_percpu_timer_init()`.
- Runtime event flow is simple: `ingenic_ost_cevt_set_next()` programs OST1, `ingenic_ost_cevt_cb()` disables the channel and invokes the clockevent handler, and `ingenic_ost_clocksource_read()` reads OST2.

## Dependencies
- Depends on the Linux clock framework, OF clock providers, IRQ mapping/request, sched_clock, and MMIO register access helpers.
- Uses the SYSOST DT clock bindings from `dt-bindings/clock/ingenic,sysost.h`.

## Integration Points
- Bound through `TIMER_OF_DECLARE(x1000_ost, "ingenic,x1000-ost", ingenic_ost_init)`.
- Exposes two child clocks back into the device tree consumer graph, so later timer setup re-enters the same node through `of_clk_get_from_provider()`.
- Registers a `clocksource` named `ingenic-ost` and a per-CPU one-shot `clock_event_device`.

## Risks
- Uses a global singleton `ingenic_ost`, so the implementation assumes only one active SYSOST instance.
- The clocksource is 32-bit, so wrap handling is delegated to generic timekeeping and depends on correct registered frequency.
- Error recovery after the late sched_clock registration is intentionally one-way; the file comments note there is no undo path.

## Test/Build Signals
- Build-time signal is the `TIMER_OF_DECLARE()` early-init path with no module wrapper.
- Runtime signals include explicit `pr_crit()`/`pr_err()` failures for missing clocks, mapping problems, or child clock registration errors.
- Successful integration should result in OF clock-provider registration plus both clocksource and clockevent registration on boot.
