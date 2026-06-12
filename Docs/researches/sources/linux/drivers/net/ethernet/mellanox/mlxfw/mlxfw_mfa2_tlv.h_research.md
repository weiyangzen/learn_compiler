# Research: sources/linux/drivers/net/ethernet/mellanox/mlxfw/mlxfw_mfa2_tlv.h

## Purpose
`mlxfw_mfa2_tlv.h` defines generic TLV header handling and typed accessor macros for MFA2 parser code. It is the low-level safety layer that validates TLV headers and payload bounds before callers interpret firmware bytes.

## Important APIs And Data Structures
- `struct mlxfw_mfa2_tlv` contains a packed TLV type and length header.
- `mlxfw_mfa2_tlv_get()` validates and returns a TLV header at a raw pointer.
- `mlxfw_mfa2_tlv_payload_get()` validates and returns the TLV payload for an expected type and size.
- `MLXFW_MFA2_TLV()` generates fixed-size typed payload accessors.
- `MLXFW_MFA2_TLV_VARSIZE()` generates variable-size typed payload accessors.

## Control Flow
Parser code obtains a raw TLV pointer, validates it with `mlxfw_mfa2_tlv_get()`, then uses a generated accessor to check the TLV type and payload size. Fixed-size accessors require the expected payload struct size; variable-size accessors accept a caller-supplied length. All accessors rely on the MFA2 file bounds check before returning pointers.

## Dependencies
- Kernel helpers and endian-aware field consumers in parser code.
- `mlxfw_mfa2_file.h` for firmware bounds checking.
- Format-specific declarations in `mlxfw_mfa2_format.h` that instantiate the macros.

## Integration Points
- `mlxfw_mfa2.c` uses the generated accessors for package, PSID, component pointer, and component descriptor parsing.
- `mlxfw_mfa2_tlv_multi.c` uses generic TLV headers to traverse child lists.
- Safe firmware flashing depends on these helpers rejecting malformed TLV pointers.

## Risks
- Length validation must use payload length, not total TLV length, consistently.
- Variable-size accessors can be misused if callers pass the wrong expected length.
- All returned pointers alias the firmware blob; callers must not write through them or outlive the file wrapper.

## Test/Build Signals
- Build signals include macro-generated accessors compiling for every format TLV type.
- Runtime tests should feed truncated TLV headers, wrong types, undersized payloads, oversized variable payloads, and boundary-aligned valid TLVs.
- Parser failures should remain clean `NULL`/error returns rather than faults.
