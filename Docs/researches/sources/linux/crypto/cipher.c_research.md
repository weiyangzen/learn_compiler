# Research: sources/linux/crypto/cipher.c

## Purpose
Provides internal helper APIs for single-block `crypto_cipher` users: validated key setting, one-block encrypt/decrypt with alignment handling, and tfm cloning support.

## Important APIs/Data Structures
- `crypto_cipher_setkey()`, `crypto_cipher_encrypt_one()`, `crypto_cipher_decrypt_one()`, `crypto_clone_cipher()`.
- Internal helpers `setkey_unaligned()` and `cipher_crypt_one()`.
- Uses `struct cipher_alg` and raw `struct crypto_tfm`.

## Control Flow
`crypto_cipher_setkey()` validates the requested key length against algorithm limits and checks pointer alignment against the cipher’s `alignmask`. If the caller’s key pointer is misaligned, it allocates a temporary aligned buffer, copies the key, calls the algorithm setkey hook, and frees the buffer with `kfree_sensitive()`.

`cipher_crypt_one()` similarly checks source/destination alignment. Misaligned blocks are copied through a stack buffer aligned to the cipher’s requirement, then passed to the algorithm’s encrypt or decrypt hook. Aligned buffers call directly into the child implementation.

`crypto_clone_cipher()` is intentionally restricted: it refuses to clone algorithms with `cra_init`, acquires a module reference, allocates a fresh tfm for the same algorithm, and copies only the tfm flags.

## Dependencies
- Crypto API internal allocation/casting helpers.
- Kernel alignment and secure-free routines.

## Integration Points
- Exported in namespace `CRYPTO_INTERNAL`; consumed by internal templates such as CMAC/CCM CBC-MAC.
- Wraps arbitrary registered cipher implementations.

## Risks
- `crypto_clone_cipher()` does not clone algorithm-specific initialized state beyond flags, which is safe only for algorithms whose context can be rederived or remains uninitialized.
- Stack-buffer alignment paths must remain consistent with `MAX_CIPHER_BLOCKSIZE` and `MAX_CIPHER_ALIGNMASK`.

## Test/Build Signals
- No module registration here; this is shared library code.
- Build signal is successful export of internal helper symbols.
