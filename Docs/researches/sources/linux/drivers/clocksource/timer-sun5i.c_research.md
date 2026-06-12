# Research: sources/linux/drivers/clocksource/timer-sun5i.c

## Purpose
This platform driver handles the Allwinner high-speed timer block, using timer1 as a free-running clocksource and timer0 as the clockevent source while adapting to runtime clock-rate changes.

## Important APIs/Data Structures
`struct sun5i_timer` stores the base, clock, notifier, cached jiffy reload, `clocksource`, and `clock_event_device`. Integration uses `clocksource_register_hz()`, `clockevents_config_and_register()`, `devm_request_irq()`, `devm_clk_notifier_register()`, and `module_platform_driver()`.

## Control Flow
`sun5i_timer_probe()` allocates state, maps resources, enables the clock, registers a clock-rate notifier, optionally deasserts reset, sets up the clocksource, and then sets up the clockevent. The notifier unregisters/re-registers the clocksource and updates the clockevent frequency when the parent clock changes.

## Dependencies
The file depends on platform-driver infrastructure, OF resources, reset control, clk notifiers, and the generic timer frameworks.

## Integration Points
It binds to `"allwinner,sun5i-a13-hstimer"` and `"allwinner,sun7i-a20-hstimer"`.

## Risks
Timekeeping continuity depends on correct notifier sequencing during clock-rate changes; the clocksource is explicitly unregistered and re-registered across rate updates. The driver also assumes a fixed channel split and uses only the low 32 bits of the source timer.

## Test/Build Signals
Signals include successful probe and IRQ request, clocksource registration followed by correct cleanup on driver removal, and stable frequency updates when the backing clock rate changes.
