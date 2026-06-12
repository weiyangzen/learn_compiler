# Research: sources/linux/drivers/crypto/starfive/jh7110-cryp.h

## Purpose
This header defines the StarFive JH7110 crypto driver’s shared register map, bitfield unions, request/device/context structures, and cross-file function declarations. It is the private coordination layer used by the core, AES, hash, and RSA implementation files.

## Important APIs and Data Structures
- Top-level register offsets: `STARFIVE_ALG_CR_OFFSET`, FIFO and interrupt offsets, and DMA length registers used by AES/hash/RSA code.
- Interrupt bits: `STARFIVE_IE_MASK_*` and `STARFIVE_IE_FLAG_*`.
- `union starfive_aes_csr`, `union starfive_hash_csr`, `union starfive_pka_cacr`, `union starfive_pka_casr`, and `union starfive_alg_cr`: typed views of hardware control/status registers.
- `struct starfive_rsa_key`: RSA key material layout shared with RSA code.
- `struct starfive_cryp_ctx`: per-transform state containing device pointer, request pointer, key material, hash mode, fallback transforms, and RSA key fields.
- `struct starfive_cryp_dev`: shared device object with clocks, reset, MMIO base, DMA channels/config, crypto engine, request-union, AEAD tag buffers, flags, error slot, and side-channel mode.
- `struct starfive_cryp_request_ctx`: per-request scratch containing CSR union, SG pointers, lengths, AAD scratch, RSA buffer, and embedded fallback ahash request storage.
- External declarations: `starfive_cryp_find_dev()`, plus register/unregister entrypoints for hash, RSA, and AES families.

## Control Flow
The header itself has no executable control flow, but it structures the runtime interactions. `jh7110-cryp.c` populates `struct starfive_cryp_dev`, AES/hash/RSA transform init functions store pointers to it in `struct starfive_cryp_ctx`, and request paths use `struct starfive_cryp_request_ctx` to hold per-operation CSR images, SG state, and fallback request storage. The bitfield unions make hardware setup code in `jh7110-aes.c` and sibling files readable and less error-prone than raw masks alone.

## Dependencies
- Linux crypto headers for AES, hash, SHA2, SM3, scatterwalk, and DMA APIs.
- Kernel delay and interrupt support used by the implementation files.
- Companion source files in the StarFive directory, especially `jh7110-cryp.c` and `jh7110-aes.c`.

## Integration Points
- Centralizes the shared ABI between the StarFive core probe logic and algorithm-family implementations.
- Exposes fallback transform members for skcipher, AEAD, ahash, and akcipher, confirming the whole module is designed around hardware-first execution with software escape hatches.
- Defines the device request union (`hreq`/`areq`/`sreq`) that allows one shared engine/device object to service multiple crypto classes serially.

## Risks
- The header is tightly coupled to hardware layout via bitfields. Compiler/endianness assumptions around bitfield packing are always worth treating carefully, though this is a common kernel pattern for local driver use.
- `MAX_KEY_SIZE` is based on `SHA512_BLOCK_SIZE`, meaning one context object reserves enough room for the largest hash/HMAC use case; that simplifies reuse but inflates per-transform memory.
- `struct starfive_cryp_request_ctx` ends with an embedded `ahash_request` because of its flexible trailing layout requirements. Any future field additions after that member would be invalid.

## Test and Build Signals
- Build signals: the header contains the only shared declarations for `starfive_*_register_algs()` and `starfive_cryp_find_dev()`, so successful module linkage depends on these interfaces remaining synchronized across files.
- Structural signals: separate CSR unions for AES, hash, and PKA show the module is architected as a single multi-function accelerator frontend.
