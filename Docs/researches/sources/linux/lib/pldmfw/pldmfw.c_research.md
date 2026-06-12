# Research: sources/linux/lib/pldmfw/pldmfw.c

## Purpose
`pldmfw.c` parses DMTF PLDM firmware update packages, matches firmware records to a device, and drives caller-provided firmware flashing operations.

## Important APIs/Data Structures
- `struct pldmfw_priv` stores parse state, image offsets, header metadata, record/component lists, CRC, and the matching record.
- Public exports are `pldmfw_flash_image()` and `pldmfw_op_pci_match_record()`.
- Parsed public structures include `struct pldmfw_record`, `struct pldmfw_desc_tlv`, and `struct pldmfw_component`.
- Caller callbacks are supplied through `struct pldmfw_ops` in the public PLDM firmware context.

## Control Flow
`pldmfw_flash_image()` allocates parse state, parses and validates the package header, records, components, and header CRC, finds the first matching record via caller ops, optionally sends package data and component tables, flashes selected components, finalizes the update, and frees all parsed allocations. Parsing advances a single offset through variable-length records and components while checking firmware bounds. PCI matching extracts PCI descriptor TLVs and compares them against the associated `struct pci_dev`.

## Dependencies
The file depends on unaligned little-endian access, CRC32, firmware blobs, device logging, PCI helpers, bitmaps, UUID matching, slab allocation, public `linux/pldmfw.h`, and private binary-layout definitions in `pldmfw_private.h`.

## Integration Points
Device drivers call `pldmfw_flash_image()` after obtaining a firmware blob and provide operations for record matching, package-data transfer, component-table transfer, component flashing, and finalization.

## Risks
Variable-length parsing is sensitive to malformed lengths; every offset move must be bounds-checked. Single-component mode skips nonmatching components but currently allocates a component before the skip path, so skipped entries need scrutiny for leaks. Callback failures abort the update after earlier side effects may already have reached hardware.

## Test/Build Signals
Tests should cover invalid UUID/revision, malformed bitmap length, truncated records/TLVs/components, CRC mismatch, no matching record, single-component filtering, PCI wildcard descriptors, and callback failure propagation. Build requires `CONFIG_PLDMFW`.

