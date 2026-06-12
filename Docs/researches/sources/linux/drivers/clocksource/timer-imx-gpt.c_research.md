# Research: sources/linux/drivers/clocksource/timer-imx-gpt.c

## Purpose
This file provides the generalized i.MX GPT timer driver across several hardware generations, exposing a free-running 32-bit clocksource/sched_clock and a oneshot clockevent.

## Important APIs/Data Structures
`struct imx_timer` carries MMIO base, clocks, IRQ, hardware type, variant ops, and a `clock_event_device`; `struct imx_gpt_data` abstracts per-generation register layout and IRQ behavior. Key framework hooks are `clocksource_mmio_init()`, `sched_clock_register()`, `clockevents_config_and_register()`, `request_irq()`, and many `TIMER_OF_DECLARE()` entries.

## Control Flow
The DT entry point selects a GPT type, maps registers, fetches clocks, and calls `_mxc_timer_init()`. That routine binds the variant ops, enables clocks, resets/programs the block, registers the clocksource, and then registers the clockevent; interrupts are acknowledged through per-variant callbacks before dispatching `event_handler`.

## Dependencies
The driver depends on OF MMIO/IRQ lookup, named clocks (`ipg`, `osc_per`, `per`), ARM delay-timer support when enabled, and the generic clocksource/clockevent subsystems.

## Integration Points
Each supported compatible string maps to a specific init path, including the i.MX6DL compatibility workaround that re-routes some `"fsl,imx6q-gpt"` style devices to the newer programming model.

## Risks
Correctness depends on choosing the right hardware variant because register semantics differ materially across GPT generations. The file also intentionally supports only one instance via a static `initialized` guard, so extra DT nodes are silently ignored after the first success.

## Test/Build Signals
Build signals include the large set of `TIMER_OF_DECLARE()` registrations and the ARM delay-timer path. Runtime signals are successful clocksource registration, IRQ request for `"i.MX Timer Tick"`, and sane oneshot behavior without `-ETIME` churn in `set_next_event`.
