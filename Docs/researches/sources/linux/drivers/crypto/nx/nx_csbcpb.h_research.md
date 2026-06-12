# Research: sources/linux/drivers/crypto/nx/nx_csbcpb.h

## Purpose
Defines the exact parameter-block and status-block layouts exchanged with the NX coprocessor for AES, GCM/CCM, XCBC, and SHA operations.

## Important APIs/Data Structures
- Per-mode CPB payload structs such as `cop_symcpb_aes_ecb`, `cop_symcpb_aes_cbc`, `cop_symcpb_aes_gcm`, `cop_symcpb_aes_ccm`, `cop_symcpb_sha256`, and `cop_symcpb_sha512`.
- `struct cop_parameter_block`: common header plus union of all mode-specific payloads.
- `struct cop_status_block`: completion metadata returned by the accelerator.
- `struct nx_csbcpb`: reserved prefix, status block, and parameter block, matching workbook layout.
- Macros for FDM bits, key size/digest size encoding, function codes, modes, property-slot indices, and `NX_CPB_*` field accessors.

## Control Flow
- Algorithm files populate the CPB fields defined here before calling `nx_hcall_sync()`.
- The core driver and algorithm implementations read back `cop_status_block.processed_byte_count` and mode-specific output fields after completion.
- Macros such as `NX_CPB_SET_KEY_SIZE()` and `NX_CPB_SET_DIGEST_SIZE()` centralize bit packing into the CPB header.

## Dependencies
- Consumed by all NX encryption implementation files and debug tooling.
- The function/mode enums are coupled to OF property indexing and `nx.c` registration logic.

## Integration Points
- This header is the binary contract between software and the NX hardware/hypervisor interface.
- Shared field names like `out_pat_or_mac`, `out_s0`, and `cv` are the cross-file glue for GCM/CCM/CBC/XCBC state carryover.

## Risks
- Packed structure layout is ABI-critical; even minor field drift would corrupt hardware requests.
- Several numeric constants serve dual roles as hardware mode identifiers and software property indices, so changes must remain synchronized across files.

## Test/Build Signals
- Header-only; compile success across all consumers is the first signal.
- Runtime validation depends on every algorithm receiving expected `processed_byte_count`, digest, IV, and tag outputs through these layouts.
