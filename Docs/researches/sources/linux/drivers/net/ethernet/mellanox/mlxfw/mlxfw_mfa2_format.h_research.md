# Research: sources/linux/drivers/net/ethernet/mellanox/mlxfw/mlxfw_mfa2_format.h

## Purpose
`mlxfw_mfa2_format.h` declares the MFA2 on-disk TLV type IDs, compression type IDs, and packed payload structures used by the parser.

## Important APIs And Data Structures
- `enum mlxfw_mfa2_tlv_type` identifies multi-part, package descriptor, component descriptor, component pointer, and PSID TLVs.
- `enum mlxfw_mfa2_compression_type` identifies uncompressed and XZ-compressed component blocks.
- Packed payload structs model package descriptors, multi-TLV headers, PSID payloads, component pointers, and component descriptors.
- `MLXFW_MFA2_TLV()` and `MLXFW_MFA2_TLV_VARSIZE()` generate typed accessors for each TLV payload.

## Control Flow
The header does not execute logic. Parser code uses generated accessors to verify TLV type and payload size before reading specific fields. Package descriptors guide component-block offsets and compression mode; device multi TLVs contain PSID and component pointer children; component descriptors locate individual firmware payloads.

## Dependencies
- `mlxfw_mfa2_file.h` and `mlxfw_mfa2_tlv.h` for bounded TLV accessor generation.
- Big-endian integer conversion in parser code that consumes packed fields.
- XZ decompression in `mlxfw_mfa2.c` for compressed payloads.

## Integration Points
- `mlxfw_mfa2.c` validates and interprets these structures.
- `mlxfw_mfa2_tlv_multi.c` traverses multi TLVs declared here.
- Firmware FSM receives parsed component data whose location and size derive from these descriptors.

## Risks
- Struct packing and field widths must match the MFA2 binary specification exactly.
- Variable-size PSID TLVs require payload-size validation before comparison.
- Compression enum values are used to decide decompression behavior; unsupported values must be rejected by parser logic.

## Test/Build Signals
- Build coverage comes from parser files including this header.
- Runtime validation includes MFA2 files with multiple devices/components, variable PSID lengths, compressed/uncompressed components, and malformed type/size combinations.
- Static analysis should catch accidental padding changes in packed structures.
