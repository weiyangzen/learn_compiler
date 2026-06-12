# Research: sources/linux/lib/pldmfw/pldmfw_private.h

## Purpose
`pldmfw_private.h` defines private packed binary-layout structures and iteration macros for PLDM firmware update package parsing.

## Important APIs/Data Structures
- `pldm_firmware_header_id` and `PACKAGE_HEADER_FORMAT_REVISION` define supported package identity.
- Packed structures model package headers, record info, descriptor TLVs, record areas, component info, and component areas.
- Iteration macros include `pldm_for_each_desc_tlv`, `pldm_for_each_record`, and `pldm_for_each_component`.

## Control Flow
The header has no runtime function bodies. Its macros compute the first and next variable-length descriptor, record, or component pointer by using embedded length fields and version-string lengths.

## Dependencies
It relies on UUID helpers, fixed-width integer types, packed/aligned attributes, and `get_unaligned_le16()` users in the C implementation for safe little-endian field access.

## Integration Points
`pldmfw.c` uses these structures and macros to walk firmware blobs while keeping raw binary layout definitions private to the PLDM library.

## Risks
The structures represent variable-length wire data and cannot be safely dereferenced for multi-byte fields without unaligned little-endian helpers. The iteration macros do not perform bounds checking themselves; callers must validate sizes before advancing.

## Test/Build Signals
Build signals include successful compilation of `pldmfw.c` with these packed definitions. Parser tests should exercise macro advancement over descriptors, records, and components with variable string and payload sizes.

