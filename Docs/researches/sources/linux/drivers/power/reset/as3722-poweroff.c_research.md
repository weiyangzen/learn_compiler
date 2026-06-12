# Research: sources/linux/drivers/power/reset/as3722-poweroff.c

## Purpose
Provides a system poweroff handler for the ams AS3722 PMIC by programming its reset-control register over the AS3722 MFD interface.

## Important APIs/Data Structures
Key data is `struct as3722_poweroff`, containing the PMIC pointer and device. Main functions are `as3722_pm_power_off`, `as3722_poweroff_probe`, and the `as3722_poweroff_driver` platform driver.

## Control Flow
Probe obtains the parent AS3722 object, allocates private state, and registers a managed `SYS_OFF_MODE_POWER_OFF` handler. The handler updates `AS3722_RESET_CONTROL_REG` with the poweroff bit and reports errors if the PMIC write fails.

## Dependencies
Depends on the AS3722 MFD core, platform devices, device-tree/module matching, and the sys-off handler API.

## Integration Points
It is built by `POWER_RESET_AS3722` and binds as the PMIC child platform device `as3722-power-off`. It integrates with the generic shutdown path through `devm_register_sys_off_handler` rather than assigning `pm_power_off` directly.

## Risks
Poweroff depends on the parent MFD regmap remaining available during shutdown. If another higher-priority poweroff handler is present, ordering matters. A failed PMIC register write leaves the system running after shutdown has been requested.

## Test/Build Signals
Build requires `MFD_AS3722`. Tests should probe the child device, trigger system poweroff, validate the AS3722 reset-control write, and check error logging with injected PMIC write failures.
