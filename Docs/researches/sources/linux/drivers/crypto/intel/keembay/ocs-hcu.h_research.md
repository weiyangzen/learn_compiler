# Research: sources/linux/drivers/crypto/intel/keembay/ocs-hcu.h

## Purpose
This header defines the private interface for the Keem Bay HCU helper layer. It gives the Crypto API core driver the device context, hashing context structures, algorithm identifiers, DMA mask, and exported helper prototypes.

## Important APIs/Data Structures
- `enum ocs_hcu_algo` encodes the supported algorithms: SHA224/256/384/512 and SM3.
- `struct ocs_hcu_dev` holds the device pointer, MMIO base, crypto engine, IRQ, completion, and error flag.
- `struct ocs_hcu_idata` and `struct ocs_hcu_hash_ctx` model the intermediate hash state exposed by the hardware.
- Declares all DMA-list and hash/HMAC helper functions used by `keembay-ocs-hcu-core.c`.

## Control Flow
- The core driver uses these declarations to allocate request state, initialize hashing contexts, create DMA lists, and dispatch update/final/digest/HMAC operations.
- `OCS_HCU_DMA_BIT_MASK` centralizes the 32-bit DMA constraint used during probe.

## Dependencies
- Uses Linux DMA types and digest-size constants such as `SHA512_DIGEST_SIZE`.
- Assumes inclusion in kernel code that already sees list, device, completion, and crypto-engine definitions.

## Integration Points
- Internal seam between the request-plumbing code and the register-programming helper.
- The shared `struct ocs_hcu_hash_ctx` makes streaming hash state explicit across file boundaries.

## Risks
- Like `ocs-aes.h`, this is a private ABI with low encapsulation; layout changes ripple through multiple translation units.
- The header exposes digest-buffer sizing and algorithm enum values directly, so misuse in callers would manifest as runtime hashing errors rather than interface negotiation failures.

## Test/Build Signals
- Build signal is successful linkage of `keembay-ocs-hcu-core.o` against `ocs-hcu.o`.
- Runtime signal is indirect but essential: multi-update hashing and HMAC requests must function through the declared helper surface.
