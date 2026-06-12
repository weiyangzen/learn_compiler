# Research: sources/linux/drivers/platform/wmi/Kconfig

## Purpose
This Kconfig file defines the ACPI-WMI core configuration menu and exposes the optional legacy WMI device naming mode plus the WMI KUnit test submenu.

## Important APIs/data structures
The main symbol is `ACPI_WMI`, a tristate depending on `ACPI && X86` and selecting `NLS`. `ACPI_WMI_LEGACY_DEVICE_NAMES` is a bool that changes WMI device naming semantics. The file also sources `drivers/platform/wmi/tests/Kconfig`.

## Control flow
Kconfig evaluation shows `ACPI_WMI` as a menuconfig. If enabled, the legacy naming option and test Kconfig file become visible. Selecting `ACPI_WMI` permits the WMI core object build in the local Makefile and enables dependent vendor WMI drivers elsewhere.

## Dependencies
The file depends on kernel Kconfig infrastructure, ACPI, X86, NLS, and the tests Kconfig file in the same driver subtree.

## Integration points
The symbol `ACPI_WMI` is consumed by `drivers/platform/wmi/Makefile` and by many platform/x86 vendor driver Kconfig entries. The legacy naming option is read in `core.c` through `IS_ENABLED(CONFIG_ACPI_WMI_LEGACY_DEVICE_NAMES)`.

## Risks
The help text frames ACPI-WMI as safe on systems without mapper devices, but dependent vendor drivers still need correct ACPI/WMI firmware. Legacy names may preserve userspace compatibility while making duplicate GUID registration fail in corner cases.

## Test/build signals
Build signals are Kconfig resolution of `CONFIG_ACPI_WMI`, optional `CONFIG_ACPI_WMI_LEGACY_DEVICE_NAMES`, and inclusion of the WMI KUnit test symbols when KUnit is enabled.
