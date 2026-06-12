# Research: sources/linux/include/acpi/nfit.h

## Purpose
Exposes a small ACPI NFIT helper for mapping an NFIT device handle to SMBIOS identity information when NVDIMM support is enabled.

## Important APIs/Data Structures
The sole API is `nfit_get_smbios_id(u32 device_handle, u16 *flags)`, with an inline `-EOPNOTSUPP` stub when `CONFIG_ACPI_NFIT` is disabled.

## Control Flow
Compile-time Kconfig selects either the real NFIT implementation or the stub. Callers pass an ACPI NFIT device handle and receive SMBIOS flags through the output pointer.

## Dependencies
Relies on kernel integer typedefs and `IS_ENABLED(CONFIG_ACPI_NFIT)` from the include environment. The device-handle format is defined in `actbl2.h`.

## Integration Points
Used by persistent-memory/NVDIMM code that correlates ACPI NFIT DIMM descriptions with SMBIOS data.

## Risks
Callers must handle `-EOPNOTSUPP` and validate the output flags only on success. Device-handle bitfields must be interpreted consistently with ACPI NFIT definitions.

## Test/Build Signals
Builds with and without `CONFIG_ACPI_NFIT` verify both paths. Runtime signal is successful SMBIOS ID lookup for NFIT-described NVDIMMs.
