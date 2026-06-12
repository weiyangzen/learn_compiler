# Research: sources/linux/drivers/clocksource/timer-mediatek.c

## Purpose
This file supports two MediaTek timer designs: the older GPT block that supplies both a clocksource and clockevent, and the newer system timer block that supplies a oneshot clockevent only.

## Important APIs/Data Structures
A shared static `timer_of to` is reconfigured per compatible. Key APIs are `timer_of_init()`, `clocksource_mmio_init()`, `sched_clock_register()`, `clockevents_config_and_register()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`mtk_gpt_init()` configures one GPT channel as a free-running clocksource/sched_clock and another as the clockevent source, then enables the event IRQ. `mtk_syst_init()` instead wires the system timer countdown register as a oneshot clockevent; both paths install different IRQ handlers and clockevent callbacks on the same `timer_of`.

## Dependencies
The file depends on `timer-of`, OF clock/base/IRQ setup, and generic clocksource/clockevent support.

## Integration Points
`"mediatek,mt6577-timer"` selects the GPT dual-role path, while `"mediatek,mt6765-timer"` selects the system-timer clockevent-only path.

## Risks
Because the same static `timer_of` object is repurposed for two hardware families, the file is implicitly single-instance and sensitive to init ordering. The GPT suspend path also contains firmware-facing interrupt acknowledgements needed to avoid suspend failures.

## Test/Build Signals
Runtime signals are successful IRQ acknowledgment setup, clocksource registration on GPT channel 2 for legacy hardware, and proper oneshot registration for the newer system-timer block.
