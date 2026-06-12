# Research: sources/linux/drivers/crypto/ccree/cc_crypto_ctx.h

## Purpose
This header centralizes CryptoCell cryptographic size constants and the core mode/algorithm enums that the ccree driver uses to describe hardware operations.

## Important APIs/Data Structures
- Size macros for DES, AES, SHA, HMAC, and generic maximum digest/block sizes.
- `enum cc_cpp_alg`: identifies policy-protected algorithm families (`AES` or `SM4`).
- `enum drv_engine_type`: hardware engine selectors.
- `enum drv_crypto_alg`: high-level crypto operation families.
- `enum drv_crypto_direction`: encrypt/decrypt direction encoding, including the combined decrypt-encrypt value used by some MAC modes.
- `enum drv_cipher_mode`: block/stream and AEAD-related hardware cipher modes such as `DRV_CIPHER_CTR`, `DRV_CIPHER_CCM`, `DRV_CIPHER_GCTR`, `DRV_CIPHER_XTS`, and `DRV_CIPHER_ESSIV`.
- `enum drv_hash_mode` and `enum drv_hash_hw_mode`: software-facing and hardware-facing hash mode IDs.

## Control Flow
- This header does not implement logic, but these enums drive most switch statements in `cc_aead.c`, `cc_cipher.c`, and `cc_driver.c`.
- Key-size validation, descriptor emission, AEAD mode selection, protected-key routing, and default hash-length lookup all depend on the symbolic constants defined here.

## Dependencies
- Includes only `<linux/types.h>`, making it a low-level shared vocabulary header rather than a subsystem implementation header.

## Integration Points
- Used by `cc_driver.h` and then transitively across the driver stack.
- Forms the common language between request setup code and descriptor-builder macros in the execution paths.
- `CC_CPP_NUM_SLOTS` and `CC_CPP_NUM_ALGS` align with CPP protected-key support exposed by `cc_cipher.c`.

## Risks
- Enum values appear to map directly onto hardware descriptor encodings. Changing numeric assignments would likely break hardware operation rather than produce compile errors.
- Constants such as AES and digest sizes are used in DMA allocation sizes and request-context scratch buffers; inconsistencies would become memory-safety issues.

## Test/Build Signals
- Build signal: widespread inclusion means breakage here would ripple immediately through many compile units.
- Runtime signal: mode enums surface in debug output and error messages, making them observable during request execution and failure handling.

