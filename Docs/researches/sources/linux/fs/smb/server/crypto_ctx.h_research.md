# Research: sources/linux/fs/smb/server/crypto_ctx.h

## Purpose
This header declares the ksmbd AEAD context pool interface used for SMB3 encryption and decryption.

## Important APIs/Data Structures
The enum defines `CRYPTO_AEAD_AES_GCM`, `CRYPTO_AEAD_AES_CCM`, and `CRYPTO_AEAD_MAX`. `struct ksmbd_crypto_ctx` contains a list node and an array of `struct crypto_aead *` transforms. Macros `CRYPTO_GCM(c)` and `CRYPTO_CCM(c)` retrieve the selected transform. Public functions create/destroy the pool, find a GCM/CCM-capable context, and release a context.

## Control Flow
There is no implementation flow in the header. Callers acquire a context with the cipher-specific find function, use the transform through the macro, then release the context after the AEAD operation.

## Dependencies
It includes `<crypto/aead.h>` and relies on list-head definitions from includers or transitive kernel headers. The sparse enum values mean the transform array must be sized to `CRYPTO_AEAD_MAX`, not to the number of algorithms.

## Integration Points
`auth.c` integrates this API into `ksmbd_crypt_message()`. Server initialization and teardown integrate with `ksmbd_crypto_create()` and `ksmbd_crypto_destroy()`.

## Risks
Callers must always release acquired contexts, including on AEAD setup failures. Direct array indexing with enum values makes out-of-range checks in the implementation important.

## Test/Build Signals
Build signals are prototype agreement with `crypto_ctx.c` and crypto API availability. Runtime signals are successful AES-GCM/AES-CCM encrypted SMB sessions and leak-free teardown.
