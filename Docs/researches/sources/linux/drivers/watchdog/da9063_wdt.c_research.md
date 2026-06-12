# Research: sources/linux/drivers/watchdog/da9063_wdt.c

## Purpose
This file implements the Dialog DA9063 PMIC watchdog. It supports discrete timeout selection, restart handling through PMIC shutdown, optional software power management, and watchdog handoff when firmware leaves the watchdog running.

## Important APIs/data structures
The watchdog uses the parent `struct da9063` as driver data. `wdt_timeout[]` maps watchdog scale selectors to seconds. Helpers include `da9063_wdt_timeout_to_sel`, `da9063_wdt_read_timeout`, `da9063_wdt_disable_timer`, and `da9063_wdt_update_timeout`.

## Control flow
Probe validates parent state, allocates a watchdog device, reads `dlg,use-sw-pm`, initializes watchdog core metadata, reads current hardware timeout, applies watchdog timeout initialization, programs the scaled timeout, marks `WDOG_HW_RUNNING` when applicable, and registers the device. Start disables then re-enables the watchdog at the requested scale. Stop disables the scale. Set_timeout only touches hardware if active, otherwise it buffers the rounded timeout in watchdog core. Ping writes `DA9063_WATCHDOG` unless the system is shutting down. Restart uses unlocked I2C SMBus transfer to write `DA9063_SHUTDOWN`.

## Dependencies
The file depends on DA9063 MFD/register headers, regmap, I2C, property helpers, watchdog core, and platform driver PM support.

## Integration points
It binds to platform name `DA9063_DRVNAME_WATCHDOG`. Restart priority is 128. Suspend/resume is enabled through `pm_sleep_ptr` and gated by the parent `use_sw_pm` flag.

## Risks
Hardware cannot store a nonzero timeout without enabling the watchdog, so inactive timeout changes are driver-buffered only. Restart must avoid regmap because it can run after interrupts are disabled. Timeout values are rounded to supported selectors.

## Test/build signals
Build requires DA9063 MFD and I2C support. Runtime testing should cover inactive versus active set_timeout, already-running handoff, software PM property behavior, reboot/poweroff ping suppression, and restart assertion.
