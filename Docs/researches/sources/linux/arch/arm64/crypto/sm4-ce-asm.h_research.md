# Research: sources/linux/arch/arm64/crypto/sm4-ce-asm.h

## Purpose
This header is the shared macro library for the arm64 SM4 Crypto Extension assembly files. It packages the repetitive round-key loading, `sm4e` round execution, and output byte-lane reshaping for 1-, 2-, 4-, and 8-block kernels.

## Important APIs/Data Structures
- `SM4_PREPARE(ptr)` loads eight vector registers of round keys from the caller-provided schedule.
- `SM4_CRYPT_BLK_BE` and `SM4_CRYPT_BLK` implement a single SM4 block in big-endian and native-endian forms.
- `SM4_CRYPT_BLK2`, `SM4_CRYPT_BLK4`, and `SM4_CRYPT_BLK8` provide the same logic for multi-block parallel batches.
- The macros rely on vector registers `v24` through `v31` holding round keys.

## Control Flow
- The header does not define control flow by itself; instead it expands into unrolled round bodies inside the assembly `.S` files.
- Each macro executes eight `sm4e` instructions, one per four-round key chunk, then performs `rev64`, `ext`, and `rev32` transforms to restore the architectural byte order.
- The `_BE` variants assume the state is already in big-endian lane order, while the native variants prepend a `rev32`.

## Dependencies
- Consumed by `sm4-ce-core.S`, `sm4-ce-ccm-core.S`, and `sm4-ce-gcm-core.S`.
- Requires the including file to define the `sm4e` macro/instruction encoding and compile for `armv8-a+crypto`.

## Integration Points
- Serves as the common contract that keeps all Crypto Extension SM4 assembly implementations using the same round-key layout and byte-order convention.
- Any change here impacts block cipher, CCM, GCM, and MAC assembly backends simultaneously.

## Risks
- This file is effectively a hidden ABI between all SM4 CE assembly files; changing register assumptions or output ordering would cascade widely.
- The byte-order normalization is easy to get wrong and is central to interoperability with the C glue layer and generic SM4 helpers.
- Because these are macros, bugs replicate into every including translation unit and can be harder to trace at debug time.

## Test/Build Signals
- There is no standalone build target; validation comes from successful assembly of all including `.S` files.
- Runtime coverage is indirect through every SM4 CE mode that uses these macros, including ECB/CBC/CTR/XTS/CCM/GCM and MAC algorithms.
