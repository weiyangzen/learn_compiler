# Research: sources/linux/drivers/power/reset/regulator-poweroff.c

## Purpose
Implements a generic regulator-based poweroff handler that disables a configured regulator during system shutdown.

## Important APIs/Data Structures
Important functions are `regulator_poweroff_do_poweroff`, `regulator_poweroff_probe`, and the `regulator_poweroff_driver` for OF compatible `regulator-poweroff`.

## Control Flow
Probe obtains the target regulator from device-tree and registers a managed `SYS_OFF_MODE_POWER_OFF` handler. The handler disables the regulator and waits briefly for power removal.

## Dependencies
Depends on OF, regulator consumer APIs, platform devices, delays, and sys-off poweroff handling.

## Integration Points
Selected by `POWER_RESET_REGULATOR`; it integrates simple board designs where cutting one regulator powers down the system.

## Risks
The named regulator must be safe to disable only at final shutdown. Shared regulators or incorrect constraints can affect other hardware before power is actually cut. If disabling fails, the system may remain on.

## Test/Build Signals
Build with OF and REGULATOR. Tests should probe with the expected supply, verify regulator disable on poweroff, check delay behavior, and inject regulator errors.
