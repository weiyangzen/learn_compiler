# Research: sources/linux/drivers/platform/x86/intel/wmi/Kconfig

## Purpose
This Kconfig fragment defines Intel WMI platform-driver configuration symbols for Slim Bootloader firmware update signaling and Intel Thunderbolt force-power control.

## Important APIs/data structures
The symbols are `INTEL_WMI` as a shared boolean selector, `INTEL_WMI_SBL_FW_UPDATE` as a tristate driver, and `INTEL_WMI_THUNDERBOLT` as a tristate driver. Both feature symbols depend on `ACPI_WMI` and select `INTEL_WMI`.

## Control flow
The file contributes menu entries to the larger platform/x86 Kconfig flow. Selecting either tristate enables compilation of its corresponding WMI driver as built-in or module.

## Dependencies
Both drivers require ACPI WMI support. The help text documents module names: `intel-wmi-sbl-fw-update` and `intel-wmi-thunderbolt`.

## Integration points
The symbols are consumed by the sibling Makefile to include `sbl-fw-update.o` or `thunderbolt.o` in module objects.

## Risks
No runtime logic is present, but unmet `ACPI_WMI` prevents driver selection. `INTEL_WMI` is a shared boolean namespace marker rather than a separate object in the sibling Makefile.

## Test/build signals
Build validation is through Kconfig selection and resulting module objects. `CONFIG_INTEL_WMI_SBL_FW_UPDATE=m/y` and `CONFIG_INTEL_WMI_THUNDERBOLT=m/y` should produce the named modules or built-in objects.
