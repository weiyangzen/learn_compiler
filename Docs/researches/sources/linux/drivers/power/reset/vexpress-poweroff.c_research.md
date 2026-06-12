# Research: sources/linux/drivers/power/reset/vexpress-poweroff.c

## Purpose
Implements ARM Versatile Express reset, shutdown, and a sysfs control for the active reset function using the vexpress configuration interface.

## Important APIs/Data Structures
Key data includes `enum vexpress_reset_func`, `vexpress_reset_do`, `vexpress_power_off`, `vexpress_restart`, sysfs attribute handlers `vexpress_reset_active_show/store`, `_vexpress_register_restart_handler`, and `vexpress_reset_probe`.

## Control Flow
Probe obtains vexpress config functions from device-tree, sets up poweroff or restart roles, creates the `active` sysfs attribute where applicable, and registers restart handlers. Poweroff/restart callbacks call `vexpress_reset_do` with the selected function and wait for firmware/hardware action.

## Dependencies
Depends on ARM/ARM64, built-in `VEXPRESS_CONFIG`, OF/property APIs, platform devices, sysfs, and reboot notifiers.

## Integration Points
Selected by `POWER_RESET_VEXPRESS`; it integrates the Versatile Express firmware configuration channel with Linux poweroff and restart.

## Risks
The vexpress config backend must be built in (`VEXPRESS_CONFIG=y`). The active reset function is user-controllable through sysfs, so validation must prevent invalid modes. Firmware call failures prevent reset/poweroff.

## Test/Build Signals
Build on ARM or ARM64 with VEXPRESS config. Tests should probe each compatible role, read/write the active sysfs file, and perform restart and poweroff on Versatile Express platforms.
