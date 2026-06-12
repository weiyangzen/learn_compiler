# Research: sources/linux/drivers/clocksource/timer-cs5535.c

## Purpose
- Provides a clockevent-only driver for the CS5535/CS5536 MFGPT timer hardware.
- Chooses a 32.768 kHz-derived input and fixed divisor to get a practical interrupt range for periodic and one-shot events.

## Important APIs and Data Structures
- Global `cs5535_event_clock` points to the allocated MFGPT timer resource; `timer_irq` is a module parameter that can influence IRQ routing.
- `cs5535_clockevent` is a static `clock_event_device` supporting periodic and one-shot modes.
- Key helper APIs come from the CS5535 MFGPT layer: `cs5535_mfgpt_alloc_timer()`, `cs5535_mfgpt_setup_irq()`, `cs5535_mfgpt_write()`, and `cs5535_mfgpt_release_irq()`.

## Control Flow
- `cs5535_mfgpt_init()` allocates any working-domain MFGPT timer, configures a CMP2 interrupt route, requests the shared IRQ, programs the scale/event mode, and registers the clockevent device.
- Runtime state changes are minimal: `mfgpt_set_periodic()` starts a fixed periodic interval, `mfgpt_next_event()` starts a one-shot interval, and `mfgpt_tick()` disables/re-arms the hardware before calling the clockevent handler.
- There is no clocksource path in this file.

## Dependencies
- Depends on the CS5535 helper layer, shared IRQ support, module infrastructure, and the generic clockevent core.
- Hardware frequency assumptions are local constants derived from the documented 32.768 kHz input clock.

## Integration Points
- Entered through `module_init(cs5535_mfgpt_init)`.
- Exposes a single `clock_event_device` named `cs5535-clockevt`.

## Risks
- IRQ routing is partly configurable, so a bad `irq=` module parameter or platform wiring can break the device even when the MFGPT itself exists.
- The implementation assumes CMP2 ownership and does not coexist with a more general-purpose MFGPT consumer in this file.
- There is no clocksource or sched_clock fallback, so the platform still needs another source for timekeeping.

## Test/Build Signals
- Build-time signals are `module_init()` and the `irq` module parameter.
- Runtime logs report timer allocation, IRQ setup, interrupt registration, and final clockevent registration.
- The fixed `clockevents_config_and_register()` range (`0xF` to `0xFFFE`) is a useful validation signal for expected timer capabilities.
