# Research: sources/linux/include/acpi/apei.h

## Purpose
Declares the Linux ACPI Platform Error Interface entry points for HEST, ERST, GHES initialization, persistent error-record access, and architecture error reporting hooks.

## Important APIs/Data Structures
Key items are `enum hest_status`, global disables `hest_disable`, `erst_disable`, and `ghes_disable`, ERST ioctl constants, `APEI_ERST_INVALID_RECORD_ID`, `acpi_hest_init()`, `acpi_ghes_init()`, ERST read/write/clear iteration APIs, `arch_apei_enable_cmcff()`, and `arch_apei_report_mem_error()`.

## Control Flow
Kconfig gates initialization helpers. If GHES or APEI support is absent, inline stubs disable or no-op the feature; otherwise callers invoke initialization during ACPI/RAS setup and use ERST APIs to enumerate records.

## Dependencies
Includes Linux ACPI definitions, CPER record definitions, and ioctl encoding. Kernel-only declarations are wrapped in `__KERNEL__`.

## Integration Points
Integrates ACPI HEST/ERST/GHES firmware error mechanisms with Linux RAS, CPER consumers, memory-error reporting, and user-visible ERST ioctls.

## Risks
Error-record buffer sizes and record lengths must be validated. Kconfig stubs can hide missing functionality unless callers check return values. Firmware records are persistent and may be malformed.

## Test/Build Signals
Builds with `CONFIG_ACPI_APEI` and `CONFIG_ACPI_APEI_GHES` exercise real declarations. Runtime signals include HEST discovery, GHES initialization logs, and ERST record enumeration/read/clear success.
