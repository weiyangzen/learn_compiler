# Research: sources/linux/drivers/platform/x86/amd/pmf/Kconfig

## Purpose
This Kconfig file defines the AMD Platform Management Framework driver and an optional debug-info switch.

## Important APIs/Data Structures
The main symbol is `AMD_PMF`, a tristate driver option. `AMD_PMF_DEBUG` enables extra debug output for OEM-provided power settings and configuration-store values.

## Control Flow
When `AMD_PMF` is enabled, the PMF Makefile builds the composite `amd-pmf` module/object. `AMD_PMF_DEBUG` conditionally compiles extra dump helpers in PMF policy files.

## Dependencies
`AMD_PMF` depends on ACPI, PCI, power supply, AMD node support, TEE, AMDTEE, AMD SFH HID, and I/O memory support; it selects `ACPI_PLATFORM_PROFILE`.

## Integration Points
The symbols are consumed by `amd/pmf/Makefile`. The selected platform-profile support is used by PMF static slider, Auto Mode, CnQF, and Smart PC policy paths.

## Risks
The driver has broad dependency requirements because it joins firmware, TEE, sensors, power supply, and platform profiles. Missing one dependency can disable the whole feature even if only a subset is needed.

## Test/Build Signals
Configuration tests should verify visibility under dependency combinations and compile both normal and `AMD_PMF_DEBUG` builds. Module builds should produce `amd_pmf`.
