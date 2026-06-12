# Research: sources/linux/crypto/aes.c

## Purpose
This file registers the generic AES block cipher implementation and several AES-based MAC-style shash algorithms built on shared library helpers. It is a relatively thin adapter from reusable AES primitives into the crypto type/registration system.

## Important APIs / Data Structures
- Block cipher callbacks:
  - `crypto_aes_setkey()`
  - `crypto_aes_encrypt()`
  - `crypto_aes_decrypt()`
- Optional MAC helpers:
  - `crypto_aes_cmac_setkey()/init()/update()/final()/digest()`
  - `crypto_aes_xcbc_setkey()`
  - `crypto_aes_cbcmac_setkey()/init()/update()/final()/digest()`
- Registered objects:
  - `struct crypto_alg alg` for `"aes"` / `"aes-lib"`
  - `struct shash_alg mac_algs[]` for `cmac(aes)`, `xcbc(aes)`, and `cbcmac(aes)` when enabled

## Control Flow
- The block cipher path is simple: setkey prepares the key schedule into `struct aes_key`, and encrypt/decrypt delegate to the AES library.
- Optional MAC algorithms wrap shared AES-CMAC/CBC-MAC/XCBC helper libraries with shash-compatible init/update/final/digest entry points.
- Module initialization registers the base AES cipher first. If any MAC algorithms are compiled in, it then registers them as shash providers; on failure it unwinds the AES registration.
- Module exit unregisters the MAC algorithms first and then the block cipher.

## Dependencies
- Depends on `<crypto/aes.h>` and `<crypto/aes-cbc-macs.h>` for the actual key schedule and MAC operations.
- Uses `<crypto/algapi.h>` and `<crypto/internal/hash.h>` for cipher and shash registration.
- Configuration-controlled on `CONFIG_CRYPTO_CMAC`, `CONFIG_CRYPTO_XCBC`, and `CONFIG_CRYPTO_CCM` for the optional MAC exports.

## Integration Points
- Supplies the generic `"aes"` cipher implementation used by higher-level modes and templates such as Adiantum.
- Supplies shash algorithms consumed by MAC users and by CCM-related code paths through `cbcmac(aes)`.
- Exposes stable crypto aliases so algorithm lookup can target either the logical name or the driver-specific `*-lib` names.

## Risks
- This file is intentionally thin, so most risk sits in correct registration and configuration gating rather than algorithm math here.
- Optional MAC registration is array-size driven; partial enablement depends on compile-time conditionals and should match the exported aliases exactly.
- Key-length constraints differ across helpers, especially XCBC’s fixed 128-bit requirement.

## Test / Build Signals
- Built when `CONFIG_CRYPTO_AES` is enabled.
- Additional aliases are emitted only when the corresponding MAC feature symbols are enabled.
- `MODULE_IMPORT_NS("CRYPTO_INTERNAL")` signals that it consumes internal crypto support rather than being a wholly standalone implementation.
