# Research: sources/linux/drivers/clocksource/timer-stm32-lp.c

## Purpose
This platform driver exposes the STM32 low-power timer as a clockevent device optimized for low-frequency operation and optional wakeup use.

## Important APIs/Data Structures
`struct stm32_lp_private` stores the regmap-backed device handle, clockevent, programmed period, prescaler, clock, and IP version. The file uses `clockevents_config_and_register()`, `devm_request_irq()`, `dev_pm_set_wake_irq()`, and `module_platform_driver()`.

## Control Flow
`stm32_clkevent_lp_probe()` retrieves the parent `stm32_lptimer` data, enables the clock, gets the IRQ, optionally marks it as a wake source, requests the IRQ, chooses a prescaler to keep the effective rate under the target threshold, and registers the clockevent. Version-specific event programming is handled by a dedicated STM32MP25 helper that polls access-complete flags.

## Dependencies
The driver depends on the parent STM32 LPTIMER MFD, regmap access, clock APIs, OF platform probing, PM wake IRQ support, and generic clockevents.

## Integration Points
It binds to `"st,stm32-lptimer-timer"` as a child platform device rather than as an early OF timer.

## Risks
Different hardware versions have materially different register-write completion rules, so the version check is critical. This file only implements a clockevent, not a clocksource, and it balances clock enables manually across suspend/resume.

## Test/Build Signals
Signals include successful probe against the parent MFD, prescaler programming, IRQ request, optional wake IRQ installation, and event programming that does not time out on version 2.3 hardware.
