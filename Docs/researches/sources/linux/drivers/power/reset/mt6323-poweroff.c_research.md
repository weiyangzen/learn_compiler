# Research: sources/linux/drivers/power/reset/mt6323-poweroff.c

## Purpose
Implements MediaTek MT6323 PMIC poweroff handling.

## Important APIs/Data Structures
Important functions are the PMIC poweroff callback, `mt6323_poweroff_probe`, and the platform driver. The driver uses parent MFD/regmap state for the MT6397/MT6323 PMIC family.

## Control Flow
Probe obtains the PMIC register map from the parent MFD and registers the poweroff handler. On poweroff, it sets the PMIC power-control bit sequence required to shut down the system.

## Dependencies
Depends on `MFD_MT6397`, regmap, platform devices, and Linux poweroff infrastructure.

## Integration Points
Selected by `POWER_RESET_MT6323`; it connects the MediaTek PMIC child device to the generic system shutdown path.

## Risks
Poweroff reliability depends on the parent MFD being alive late in shutdown and on correct PMIC register values. Multiple poweroff providers may compete for global/sys-off priority.

## Test/Build Signals
Build with `MFD_MT6397`. Runtime tests should verify probe through the PMIC MFD, PMIC register writes on shutdown, and error behavior when regmap updates fail.
