# Research: sources/linux/include/acpi/actbl1.h

## Purpose
`actbl1.h` provides packed C layouts for many ACPI tables not directly consumed by core ACPICA but needed by OS drivers, RAS, DMA/IOMMU, CXL, debug, firmware performance, timer, and disassembler code. It extends the common table foundation from `actbl.h`.

## Important APIs/data structures
The file defines many table signatures, including `AEST`, `ASF!`, `ASPT`, `BERT`, `BGRT`, `BOOT`, `CEDT`, `CPEP`, `CSRT`, `DBG2`, `DBGP`, `DMAR`, `DRTM`, `DTPR`, `ECDT`, `EINJ`, `ERST`, `FPDT`, `GTDT`, `HEST`, `HMAT`, `HPET`, `IBFT`, `MSCT`, `NBFT`, and related reserved/undefined signatures. Common helpers include `struct acpi_subtable_header`, `struct acpi_subtbl_hdr_16`, and `struct acpi_whea_header`. Major table families in this file include ASPT, ASF, BERT, BGRT, BOOT, CDAT, CEDT, CPEP, CSRT, DBG2/DBGP, DMAR, DRTM, DTPR, ECDT, EINJ, ERST, FPDT/S3PT, GTDT, and later RAS/memory/platform tables.

## Control flow
The header is declarative. Runtime code locates a table by signature, validates the common ACPI header, then walks variable-length subtables by type and length using the family-specific headers and enums. For instruction tables such as EINJ/ERST, OS code interprets action/instruction entries to perform firmware-mediated error injection or record serialization.

## Dependencies
The file depends on `struct acpi_table_header` and `struct acpi_generic_address` from `actbl.h`, ACPICA fixed-width types, and one-byte packing. It intentionally avoids C bitfields and uses masks/enums for flags so firmware-provided binary tables remain portable.

## Integration points
Linux ACPI consumers use these layouts in RAS (`BERT`, `EINJ`, `ERST`, `HEST`), IOMMU (`DMAR`), CXL/CDAT/CEDT handling, debug console discovery (`DBG2`, `DBGP`), ARM timer discovery (`GTDT`), firmware performance (`FPDT`), embedded controller boot resources (`ECDT`), and other platform drivers. The AML disassembler can also use these definitions to decode table payloads.

## Risks
The largest risk is trusting malformed variable-length firmware data: subtable length, count, offset, and array fields must be bounds-checked by consumers. Packed structures may contain unaligned 64-bit fields, so direct access can be architecture-sensitive. The file is broad and spec-driven; adding or changing a definition without matching the ACPI specification can break unrelated drivers.

## Test/build signals
Build signals include ACPI table parser users for RAS, IOMMU, CXL, debug, timer, and platform code. Runtime signals include successful parsing of representative DMAR, CEDT/CDAT, DBG2, GTDT, BERT/EINJ/ERST, and FPDT tables, plus robust rejection of malformed subtable lengths and offsets.
