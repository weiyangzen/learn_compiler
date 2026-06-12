# Research: sources/linux/drivers/platform/x86/intel/int1092/Kconfig

## Purpose
This Kconfig file enables the Intel INT1092 Specific Absorption Rate driver, which exposes BIOS SAR mode data for modem RF power regulation.

## Important APIs/Data Structures
`INTEL_SAR_INT1092` is a tristate symbol depending on ACPI. The help text describes the ACPI-to-userspace flow for device mode, antenna table, baseband table, and SAR table indexes.

## Control Flow
When selected, the parent Makefile enters `int1092/` and the local Makefile builds `intel_sar.o`.

## Dependencies
The only Kconfig dependency is ACPI because the driver uses ACPI DSM and notify interfaces. Userspace and modem communication are outside the kernel driver.

## Integration Points
This symbol maps to the platform driver for ACPI ID `INTC1092`. Userspace reads sysfs data and applies regulation to an Intel M.2 modem through mechanisms such as MBIM.

## Risks
Kconfig cannot validate platform DSM shape; unsupported firmware only fails at runtime. The driver exposes regulatory data but does not itself enforce RF power limits.

## Test/Build Signals
Expected build output is `intel_sar.ko` or a built-in object. Runtime availability requires an `INTC1092` ACPI device and the expected SAR DSM UUID.
