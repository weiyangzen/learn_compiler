# Research: sources/linux/drivers/platform/x86/amd/hsmp/Kconfig

## Purpose
This Kconfig file defines AMD HSMP support and splits probing into ACPI and legacy platform-device variants.

## Important APIs/Data Structures
`AMD_HSMP` is the shared tristate selected by front-end drivers. `AMD_HSMP_ACPI` enables ACPI-object probing and selects the common layer. `AMD_HSMP_PLAT` enables platform-device probing for systems without an HSMP ACPI object.

## Control Flow
The menu is visible when `AMD_NODE` or `COMPILE_TEST` is available. Selecting either front end selects the common `AMD_HSMP` object and optional HWMON integration is permitted through `depends on HWMON || !HWMON`.

## Dependencies
ACPI probing requires ACPI. Both paths depend on AMD node or compile-test support and optionally integrate with HWMON.

## Integration Points
The symbols are consumed by the HSMP Makefile to build `hsmp_common`, `amd_hsmp`, and `hsmp_acpi` objects.

## Risks
Having two probing paths requires runtime exclusion in the platform driver when ACPI devices are present. Misconfigured dependencies can create duplicate access to the same mailbox.

## Test/Build Signals
Build matrix should cover ACPI-only, platform-only, both enabled, HWMON enabled/disabled, and compile-test configurations.
