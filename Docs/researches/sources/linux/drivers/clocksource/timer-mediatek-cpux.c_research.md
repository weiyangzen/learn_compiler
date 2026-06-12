# Research: sources/linux/drivers/clocksource/timer-mediatek-cpux.c

## Purpose
This file exposes the MediaTek CPUX GPT wrapper as a clockevent-only device used to feed the architectural timer path on affected SoCs.

## Important APIs/Data Structures
A static `timer_of to` carries only base and clock resources plus the embedded `clock_event_device`. The driver uses indexed MMIO helpers (`mtk_cpux_readl()` / `mtk_cpux_writel()`), `clockevents_config_and_register()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`mtk_cpux_init()` initializes `timer_of`, validates the reported frequency, forces the divider to generate a 13 MHz timer clock from the 26 MHz source, enables all CPUX timers, and registers the clockevent. Shutdown and resume only mask or unmask interrupts because the hardware block must remain running.

## Dependencies
It depends on `timer-of`, CPU mask handling, and the generic clockevents framework.

## Integration Points
The driver binds to `"mediatek,mt6795-systimer"` and intentionally omits `TIMER_OF_IRQ` because the AArch64 architectural timer PPIs are expected to deliver interrupts.

## Risks
The code explicitly warns that disabling the hardware timer can crash the platform or break trusted firmware power management, so lifecycle handling is intentionally constrained. It also tolerates unsupported rates to preserve debuggability, which means a booting system can still have bad timing.

## Test/Build Signals
Useful signals are the warning on unsupported frequencies, successful divider programming, and clockevent registration at the `timer_of_rate()` seen after initialization.
