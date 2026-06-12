# Research: sources/linux/crypto/authenc.c

## Purpose
Implements the `authenc` AEAD template used heavily by IPsec: it composes an authentication hash and a symmetric cipher into an encrypt-then-MAC wrapper with Crypto API template registration.

## Important APIs/Data Structures
- `crypto_authenc_extractkeys()`: parses the netlink-style combined key blob into auth/encryption subkeys.
- `crypto_authenc_setkey()`: programs child ahash and skcipher instances.
- `crypto_authenc_encrypt()` / `crypto_authenc_decrypt()`: AEAD request entry points.
- `crypto_authenc_genicv()` and `crypto_authenc_decrypt_tail()`: MAC generation/verification helpers.
- `struct authenc_instance_ctx`: spawned child algorithms plus `reqoff`.
- `struct crypto_authenc_ctx`: live child tfms.
- `struct authenc_request_ctx`: request-local scatterlists and shared tail buffer.

## Control Flow
Template creation (`crypto_authenc_create()`) validates requested child algorithms, spawns an ahash and skcipher template dependency, synthesizes instance names, and sizes request/private contexts. `reqoff` is set to twice the hash digest size so the tail buffer can hold both computed and received tags.

On encryption, the code skips associated data using `scatterwalk_ffwd()`, optionally copies AAD to the destination, submits the skcipher request, and then computes the MAC over `assoclen + cryptlen`. If encryption completed synchronously, `crypto_authenc_genicv()` writes the ICV directly to the end of the destination; if asynchronous, completion callbacks continue the chain and suppress duplicate `-EINPROGRESS`/`-EBUSY` notifications.

On decryption, it first digests the associated data plus ciphertext minus the tag, compares the computed hash against the appended tag in `crypto_authenc_decrypt_tail()`, and only then decrypts the payload.

## Dependencies
- Crypto API internals for AEAD, ahash, and skcipher templates/spawns.
- Scatterlist walking/copy helpers.
- Netlink attribute parsing for composite keys.

## Integration Points
- Registered as the `authenc` template via `crypto_register_template()`.
- Used by IPsec stack configurations that need independent auth and encryption primitives.

## Risks
- Correctness depends on strict key blob formatting and aligned `rtattr` payload sizing.
- The request tail layout is manually packed; digest-size changes directly affect request sizing logic.
- Decrypt path assumes the caller supplies `cryptlen >= authsize`.

## Test/Build Signals
- Template module only; no built-in tests here.
- Module aliases `authenc` for automatic resolution.
- Failure surfaces primarily through template creation, key parsing, or tag verification returning `-EBADMSG`.
