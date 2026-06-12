# Research: sources/linux/drivers/power/reset/syscon-reboot-mode.c

## Purpose
Implements a reboot-mode provider that writes command magic values into a syscon register.

## Important APIs/Data Structures
`struct syscon_reboot_mode` contains a `struct reboot_mode_driver`, regmap, offset, and mask. Important functions are `syscon_reboot_mode_write`, `syscon_reboot_mode_probe`, and the platform driver.

## Control Flow
Probe obtains the syscon regmap and DT offset/mask, initializes the reboot-mode driver write callback, and registers it through `devm_reboot_mode_register`. On reboot notification, the callback writes the selected magic into the syscon field.

## Dependencies
Depends on OF, `MFD_SYSCON`, regmap, platform devices, and the reboot-mode core.

## Integration Points
Selected by `SYSCON_REBOOT_MODE`; it connects device-tree `mode-*` properties to a persistent or latched syscon register used by firmware/bootloaders.

## Risks
Wrong offset or mask can corrupt unrelated syscon fields. Magic value zero is ignored by the core. The syscon register must retain or expose the value across reset for the design to work.

## Test/Build Signals
Build with `SYSCON_REBOOT_MODE`. Tests should check sysfs mode listing, command-to-magic mapping, regmap update masking, and firmware observation after reboot.
