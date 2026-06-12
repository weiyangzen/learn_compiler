# Research: sources/linux/drivers/power/reset/tps65086-restart.c

## Purpose
Implements restart support for the TI TPS65086 PMIC.

## Important APIs/Data Structures
Important functions are `tps65086_restart_notify`, `tps65086_restart_probe`, the platform ID table, and `tps65086_restart_driver`.

## Control Flow
Probe obtains the parent TPS65086 device/regmap and registers a managed restart sys-off handler. The handler writes the PMIC register bit sequence that requests reset.

## Dependencies
Depends on `MFD_TPS65086`, platform devices, PMIC register definitions, and sys-off restart APIs.

## Integration Points
Selected by `POWER_RESET_TPS65086`; it exposes PMIC-controlled restart to the kernel reboot path.

## Risks
PMIC register writes must happen while the parent MFD remains accessible. Wrong priority can lose to another restart provider. A failed write leaves the system running.

## Test/Build Signals
Build with TPS65086 MFD support. Runtime tests should probe the platform child and verify PMIC reset register writes during reboot.
