# Research: sources/linux/include/acpi/actbl2.h

## Purpose
Defines a large set of ACPICA ACPI table signatures, packed table headers, subtables, flags, and helper macros for tables not consumed solely by the ACPICA core. It is firmware ABI documentation in C form for drivers and table parsers.

## Important APIs/Data Structures
Key structures include many `acpi_table_*` roots and nested subtables for AEST, BERT, CEDT, CPEP, CSRT, DBG2, DMAR, EINJ, ERST, GTDT, HEST, HMAT, IORT, IVRS, MPAM, NFIT, NHLT, PCCT, PPTT, RASF/RAS2, RHCT, RIMT, SDEV, SVKL, SWFT, and TDEL. Important macros include table signatures, subtable type enums, bit masks, and NFIT device-handle build/extract helpers.

## Control Flow
There is no runtime flow. Consumers parse binary tables by reading a common table header, switching on subtable type fields, and advancing by length fields. Several flexible-array members mark variable-length payloads.

## Dependencies
Requires core ACPICA types such as `struct acpi_table_header`, `struct acpi_subtable_header`, `struct acpi_generic_address`, integer typedefs, and packing rules from surrounding ACPICA headers.

## Integration Points
Linux ACPI, memory, RAS, IOMMU, audio, processor topology, persistent memory, PCC, and platform security drivers use these layouts when decoding firmware-provided tables. `nhlt.h`, `pcc.h`, `ghes.h`, and `nfit.h` depend on structures declared here.

## Risks
The structures are byte-packed ABI. Field order, width, enum values, and mask definitions must not drift from the ACPI specification. Variable-length tables require bounds validation before pointer arithmetic. C bitfields are intentionally avoided.

## Test/Build Signals
Compile coverage comes from ACPI-enabled kernel builds and drivers including specific table definitions. Runtime signals include successful ACPI table discovery, no table-length parser warnings, and feature-specific probing for NFIT, HEST/GHES, NHLT, PCCT, PPTT, and IORT users.
