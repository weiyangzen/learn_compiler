# Research: sources/linux/drivers/scsi/aic7xxx/aiclib.h

## Purpose
This header provides portable SCSI utility definitions used by the aic7xxx Linux driver family. It defines SCSI sense command/data layouts, sense-key constants, a large-disk geometry helper, a big-endian 4-byte conversion helper, and PCI ID table construction macros.

## Important APIs/data structures
`struct scsi_sense` models a six-byte REQUEST SENSE command. `struct scsi_sense_data` models fixed-format sense data and defines masks for error code, validity, sense key, ILI/EOM/filemark, sense-key-specific fields, and minimum/full sizes. `aic_sector_div()` wraps Linux `sector_div()` for capacity geometry math. `scsi_4btoul()` converts four big-endian bytes to `uint32_t`. `GETID`, `ID_C`, `ID2C`, `IDIROC`, and `ID16` help build PCI device ID table entries for multiple device/class variants.

## Control flow
The only runtime control flow is in the two static inline helpers. `aic_sector_div()` divides a `sector_t` capacity by `heads * sectors` through `sector_div()` and returns the resulting sector count as an `int`. `scsi_4btoul()` shifts and ORs four bytes into host-endian integer form. The PCI macros expand at compile time into initializer rows or multiple ID variants.

## Dependencies
The file assumes Linux kernel types and macros such as `uint8_t`, `uint32_t`, `sector_t`, `sector_div()`, `PCI_ANY_ID`, and PCI class constants are available from surrounding includes. The PCI ID helper macros depend on driver-local ID macros such as `ID()` and masks like `ID_ALL_IROC_MASK` being defined by the including file.

## Integration points
Sense data constants are consumed by SCSI error-handling paths and status interpretation in the aic7xxx driver. `scsi_4btoul()` is also used by SCSI IU helpers for response and sense offsets. PCI ID macros integrate with host adapter PCI match tables, compressing large sets of related Adaptec IDs into macro-expanded initializer lists.

## Risks
`aic_sector_div()` returns `int`, so very large post-division capacities can truncate depending on caller expectations. `scsi_4btoul()` shifts promoted `uint8_t` values; callers must pass at least four valid bytes. The PCI macros are dense and rely on including-file context, so misuse can generate incorrect match table entries without local compiler errors beyond initializer mismatch.

## Test/build signals
Useful build signals are successful compilation of aic7xxx PCI ID tables and consumers of sense structures. Unit-style checks should validate `scsi_4btoul()` for representative byte arrays, `aic_sector_div()` behavior around large capacities, and macro-expanded PCI IDs for wildcard and class-code expectations.
