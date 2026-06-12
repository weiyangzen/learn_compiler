# Research: sources/linux/include/linux/keyctl.h

## Purpose
This header provides kernel-side structures for keyctl public-key operations, extending the UAPI definitions with in-kernel query and operation parameter objects.

## Important APIs/Data Structures
`struct kernel_pkey_query` reports supported operations, key size, and maximum input/output sizes for sign, verify, encrypt, and decrypt. `enum kernel_pkey_operation` enumerates encrypt, decrypt, sign, and verify. `struct kernel_pkey_params` carries the target `struct key`, encoding, hash algorithm, adjusted info string, input lengths, output or second-input length, and selected operation.

## Control Flow
Keyctl public-key handlers receive parsed parameters, inspect `op`, validate algorithm/encoding, and use the length fields to size buffers. Query paths fill `kernel_pkey_query` so callers can preflight operation limits.

## Dependencies
It includes `uapi/linux/keyctl.h` and references `struct key` from the key subsystem. Fixed-width UAPI integer types keep the ABI-compatible sizing explicit.

## Integration Points
The structures bridge userspace keyctl requests and in-kernel asymmetric key implementations. They are consumed by key types that implement public-key cryptographic operations.

## Risks
Length fields are user-influenced after parsing and must be bounds-checked. `info` is explicitly modified/releasable state, so ownership rules must be respected. Operation-specific union fields must match `op`.

## Test/Build Signals
Tests should exercise each pkey operation, unsupported algorithm reporting, max-size boundaries, and verify's second input length. Build signals are primarily consumers needing `struct key` visibility and UAPI keyctl constants.
