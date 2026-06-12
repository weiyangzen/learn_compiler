# Research: sources/linux/include/acpi/platform/aclinux.h

## Purpose
Defines Linux-specific ACPICA configuration for both in-kernel and user-space builds, including type-width selection, OS service aliases, include policy, logging prefixes, and stubs when ACPI is disabled.

## Important APIs/Data Structures
Key macros include `ACPI_USE_SYSTEM_CLIBRARY`, `ACPI_USE_SYSTEM_INTTYPES`, `ACPI_MACHINE_WIDTH`, `ACPI_EXPORT_SYMBOL`, `acpi_cache_t`, spinlock typedef mappings, `ACPI_EXTERNAL_RETURN_*` stubs, message prefixes, and `ACPI_STRUCT_INIT`.

## Control Flow
Preprocessor branches split `__KERNEL__` from user space. Kernel builds enforce inclusion through `<linux/acpi.h>`, map Kconfig options to ACPICA features, include Linux headers, and define stubs if `CONFIG_ACPI` is off. User-space builds infer 32/64-bit machine width from architecture macros.

## Dependencies
Depends on Linux kernel headers, Kconfig macros, architecture ACPI environment overrides, or standard C headers in user space.

## Integration Points
This is the main Linux binding layer between ACPICA and Linux memory allocation, locks, exports, integer types, logging, PCI, debugger, and reduced-hardware configuration.

## Risks
Direct inclusion of ACPICA headers in kernel code is rejected. Incorrect machine-width detection or type mapping would break ACPICA ABI assumptions. Stubs must match real function signatures.

## Test/Build Signals
Compile success with `CONFIG_ACPI` enabled and disabled is important. User-space ACPICA utilities should build with correct architecture width. Kernel logs should use the Linux ACPI message prefixes.
