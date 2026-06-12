# Research: sources/linux/drivers/platform/x86/tuxedo/nb04/Makefile

## Purpose
Builds the TUXEDO NB04 WMI AB driver from its implementation and shared WMI utility objects.

## Important APIs/Data Structures
Defines `tuxedo_nb04_wmi_ab-y := wmi_ab.o` and appends `wmi_util.o`, then emits `tuxedo_nb04_wmi_ab.o` under `obj-$(CONFIG_TUXEDO_NB04_WMI_AB)`.

## Control Flow
When `CONFIG_TUXEDO_NB04_WMI_AB` is enabled, kbuild links both object files into one built-in object or module depending on the tristate value.

## Dependencies
Relies on `wmi_ab.c` for the driver and HID LampArray behavior, and `wmi_util.c` for fixed-size WMI method wrappers. Kconfig supplies the WMI/HID dependency gating.

## Integration Points
This Makefile is reached from `drivers/platform/x86/tuxedo/Makefile`. It produces the module name documented in the NB04 Kconfig help.

## Risks
The driver is split across two objects, so removing `wmi_util.o` would create unresolved symbols for `tux_wmi_xx_8in_80out()` and `tux_wmi_xx_496in_80out()`.

## Test/Build Signals
Successful compilation should show both `wmi_ab.o` and `wmi_util.o` linked into `tuxedo_nb04_wmi_ab.o`. Module builds should generate `tuxedo_nb04_wmi_ab.ko`.
