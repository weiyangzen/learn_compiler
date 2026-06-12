# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-des.h

## Purpose
- Declares the EIP93 DES and 3DES skcipher algorithm templates for external registration.
- Mirrors `eip93-aes.h` for the DES-family subset of the cipher frontend.

## Important APIs/Data Structures
- Exposes `extern struct eip93_alg_template` for `eip93_alg_ecb_des`, `eip93_alg_cbc_des`, `eip93_alg_ecb_des3_ede`, and `eip93_alg_cbc_des3_ede`.
- Defines no new helper functions or local data structures.

## Control Flow
- This header has no runtime execution.
- The declared templates are pulled into `eip93-main.c`'s central algorithm list and registered only if the hardware reports `EIP93_PE_OPTION_TDES`.

## Dependencies
- Requires `struct eip93_alg_template` to be visible from previously included EIP93 headers.
- Couples to the DES/3DES template definitions in `eip93-cipher.c`.

## Integration Points
- Lets the platform driver treat DES-family support as one subset within the global `eip93_algs[]` registry.
- Indirectly ties DES requests to the same shared DMA/descriptor path used by AES and AEAD operations.

## Risks
- The header depends on include order for type availability.
- Symbol drift between these declarations and `eip93-cipher.c` would surface only at link time.

## Test/Build Signals
- Successful linkage between `eip93-main.c` and `eip93-cipher.c` is the main build signal.
- Runtime presence is visible through successful `crypto_register_skcipher()` calls for the DES and 3DES templates when supported by the hardware.
