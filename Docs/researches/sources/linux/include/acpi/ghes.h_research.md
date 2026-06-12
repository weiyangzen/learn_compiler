# Research: sources/linux/include/acpi/ghes.h

## Purpose
Defines Generic Hardware Error Source state and helper APIs for ACPI APEI/GHES error handling, error-status parsing, and notifier registration.

## Important APIs/Data Structures
Key structures are `struct ghes`, `struct ghes_estatus_node`, and `struct ghes_estatus_cache`. Important helpers include `ghes_register_vendor_record_notifier()`, `devm_ghes_register_vendor_record_notifier()`, `ghes_get_devices()`, `ghes_estatus_pool_init()`, `acpi_hest_get_payload()`, `acpi_hest_get_record_size()`, `acpi_hest_get_next()`, `apei_estatus_for_each_section`, and report-chain registration.

## Control Flow
GHES instances are created per firmware error source. Error handlers read an error-status block, iterate sections with `apei_estatus_for_each_section`, and dispatch records. Kconfig stubs remove device-list and SEA support when disabled.

## Dependencies
Includes `acpi/apei.h` and `acpi/hed.h`, and relies on HEST structures from ACPICA table headers plus Linux list, timer, notifier, atomic, RCU, and device types.

## Integration Points
Connects firmware HEST/GHES records to Linux RAS, CPER decoding, vendor record consumers, HED notifications, SEA handling, and report notifier chains.

## Risks
Error-status blocks are variable length and may use version-specific headers, so size and length calculations must be exact. Handler contexts can include IRQ/NMI-like paths with strict allocation and locking constraints.

## Test/Build Signals
Build with `CONFIG_ACPI_APEI_GHES` and `CONFIG_ACPI_APEI_SEA` covers real paths; disabled configs cover stubs. Runtime signals include GHES source registration and parsed CPER sections without bounds warnings.
