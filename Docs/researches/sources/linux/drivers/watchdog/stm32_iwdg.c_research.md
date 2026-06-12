# Research: sources/linux/drivers/watchdog/stm32_iwdg.c

## Purpose
This driver controls STM32 independent watchdog hardware and the STM32MP1 variant with peripheral clock and early wakeup support. It calculates prescaler/reload values from the LSI rate, supports optional pretimeout IRQ notification, and registers through the watchdog framework.

## Important APIs/data structures
`struct stm32_iwdg_data` captures variant capabilities: `has_pclk`, `has_early_wakeup`, and `max_prescaler`. `struct stm32_iwdg` stores the watchdog device, variant data, MMIO base, clocks, and LSI rate. Important callbacks are start, ping, set timeout, set pretimeout, and the early wakeup ISR.

## Control flow
Probe gets variant data, maps registers, enables required clocks with devm cleanup, initializes timeout limits from prescaler/reload math, optionally sets up early wakeup IRQ and wake source handling, sets nowayout, and registers the watchdog. Start enables write access, programs prescaler/reload and optional early wakeup window, enables the watchdog, waits for update bits to clear, and reloads. If boot-enabled handling is configured, probe starts with deterministic values and marks hardware running.

## Dependencies
The driver depends on clocks, MMIO, platform and OF match APIs, interrupt handling, wake IRQ helpers, polling helpers, and watchdog core.

## Integration points
It matches `st,stm32-iwdg` and `st,stm32mp1-iwdg`. Early wakeup support changes `wdd->info` to advertise `WDIOF_PRETIMEOUT` and calls `watchdog_notify_pretimeout()` from the ISR.

## Risks
The hardware cannot be stopped once enabled, so there is no `.stop` callback and nowayout is forced from `WATCHDOG_NOWAYOUT`. Pretimeout defaults to three-quarters of timeout if unset. Prescaler rounding and reload bounds must be correct for low LSI rates.

## Test/build signals
Build should cover both variants, optional IRQ, and wakeup-source paths. Runtime tests should verify timeout math, active timeout changes, pretimeout IRQ acknowledgment, wake IRQ setup failure, boot-enabled handling, missing clocks, zero rate, and poll timeout while updating registers.
