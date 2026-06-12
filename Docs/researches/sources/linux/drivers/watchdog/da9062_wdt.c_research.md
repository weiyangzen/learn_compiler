# Research: sources/linux/drivers/watchdog/da9062_wdt.c

## Purpose
This file implements watchdog support for Dialog DA9062 and DA9061 PMICs. It supports watchdog-core operation, restart handling through a PMIC shutdown command, optional software power-management stop/start, and handoff from a running bootloader watchdog.

## Important APIs/data structures
`struct da9062_watchdog` holds the parent `struct da9062`, embedded watchdog device, and `use_sw_pm` flag. `wdt_timeout[]` maps selectors to seconds. Helpers convert requested seconds to selector values, read the current selector, reset the watchdog, and update the timeout register.

## Control flow
Probe gets the parent MFD state, reads optional `dlg,use-sw-pm`, initializes watchdog limits and restart priority, reads any existing hardware timeout, applies DT timeout overrides, and sets `WDOG_HW_RUNNING` if the watchdog was already enabled. Start writes the selected timeout scale after disabling and waiting. Stop disables the scale. Ping writes the watchdog reset bit unless the system is past `SYSTEM_RUNNING`. Restart bypasses regmap and uses unlocked I2C SMBus access to issue PMIC shutdown.

## Dependencies
The driver depends on DA9062 MFD/register definitions, regmap, I2C, watchdog core, platform/OF/property APIs, and delay helpers.

## Integration points
It binds as `da9062-watchdog` with OF compatible `dlg,da9062-watchdog`. Watchdog core restart priority is 128. Optional `dlg,use-sw-pm` controls suspend/resume stop/start behavior.

## Risks
Timeouts are rounded up to the next supported selector. The restart path intentionally avoids regmap for atomic-late operation; changes must preserve that constraint. PM suspend only acts when the property is present, so platform policy matters.

## Test/build signals
Build requires DA9062 MFD and I2C support. Runtime validation should cover selector rounding, already-running handoff, restart path, `dlg,use-sw-pm` suspend/resume, and avoidance of pings during reboot/poweroff.
