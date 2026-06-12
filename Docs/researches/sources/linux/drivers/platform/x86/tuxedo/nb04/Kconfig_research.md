# Research: sources/linux/drivers/platform/x86/tuxedo/nb04/Kconfig

## Purpose
Declares the TUXEDO NB04 WMI AB platform driver option, which exposes keyboard backlight control through a virtual HID LampArray device on supported TUXEDO notebooks.

## Important APIs/Data Structures
Defines `CONFIG_TUXEDO_NB04_WMI_AB` as a tristate option named "TUXEDO NB04 WMI AB Platform Driver". It depends on `ACPI_WMI` for WMI transport and `HID` for virtual HID device registration.

## Control Flow
Kconfig presents the option when its dependencies are satisfiable. If built as a module, the help text states the module name is `tuxedo_nb04_wmi_ab`.

## Dependencies
Requires ACPI WMI support and HID core support. The driver implementation also checks DMI at module init and will not bind on untested systems.

## Integration Points
Feeds the NB04 Makefile conditional `obj-$(CONFIG_TUXEDO_NB04_WMI_AB)`, which builds `wmi_ab.o` and `wmi_util.o` into the module.

## Risks
Kconfig cannot express the runtime DMI allowlist, so enabling the symbol does not guarantee the driver will load on every WMI device exposing the GUID. Missing HID or WMI dependencies would make the driver uncompilable.

## Test/Build Signals
`CONFIG_TUXEDO_NB04_WMI_AB=y` or `m` should select compilation of the NB04 module. `modinfo tuxedo_nb04_wmi_ab` and dependency resolution against WMI/HID are useful build outputs.
