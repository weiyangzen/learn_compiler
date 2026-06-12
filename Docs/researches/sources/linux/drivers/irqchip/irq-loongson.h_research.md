# Research: sources/linux/drivers/irqchip/irq-loongson.h

## Purpose
This header defines the internal ACPI-facing interfaces used by Loongson irqchip drivers. It lets separate controllers in the Loongson interrupt cascade initialize child domains from MADT records without creating circular C declarations in each source file.

## Important APIs/Data Structures
The file declares `find_pch_pic()` and ACPI initialization entry points for LIOINTC, EIOINTC, AVEC, HTVEC, PCH LPC, PCH PIC, and PCH MSI. The signatures pass parent `struct irq_domain *` values and architecture-specific ACPI MADT records such as `struct acpi_madt_lio_pic`, `struct acpi_madt_ht_pic`, `struct acpi_madt_bio_pic`, and `struct acpi_madt_msi_pic`.

## Control Flow
There is no executable control flow in the header. It documents the call graph used by implementations: upper interrupt controllers create parent domains, parse lower-level MADT entries, and call these functions to create child domains. For example, LIOINTC can call HTVEC initialization, HTVEC can call PCH PIC/MSI initialization, and PCH PIC can call PCH LPC initialization.

## Dependencies
The declarations require types from Linux irqdomain and ACPI headers to be visible to including C files. The header itself relies on the including translation unit to have included the necessary type definitions.

## Integration Points
The header is included by the Loongson irqchip source files that participate in ACPI cascade setup. It is not an exported UAPI; it is a private driver-internal contract under `drivers/irqchip`.

## Risks
Because the file only contains declarations, mismatches with implementations will surface as compile or link errors. Adding a new Loongson ACPI controller requires keeping this header and the call sites aligned. Missing feature guards could expose prototypes for controllers that are disabled by Kconfig, relying on call-site guards to avoid unresolved references.

## Test/Build Signals
The main signal is successful compilation and linking of Loongson irqchip combinations under OF-only, ACPI-enabled, AVEC, and non-AVEC builds.
