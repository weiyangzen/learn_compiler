# Research: sources/linux/crypto/echainiv.c

## Purpose
`echainiv.c` implements the `echainiv` AEAD generator-IV template. It derives an IV from a sequence number and a per-key salt, encrypts that IV with the same key as the payload cipher, and is intended for authenc-style “authenticate after encrypt” constructions.

## Important APIs and Data Structures
The main request handlers are `echainiv_encrypt()` and `echainiv_decrypt()`.

Template creation is handled by `echainiv_aead_create()`, which uses generic geniv allocation helpers and configures `struct aead_geniv_ctx` as the runtime context.

## Control Flow
For encryption, the file checks that `cryptlen >= ivsize`, forwards to the child AEAD, copies plaintext to destination when the request is out-of-place, and sets up the child request over the destination buffer. It extracts the trailing 64-bit sequence number from the request IV, zeros the IV buffer, copies the first ciphertext block into it, and then iteratively mixes the salt and sequence number into every 8-byte chunk before calling `crypto_aead_encrypt()` on the child.

For decryption, it extracts the embedded IV from the source AAD area into `req->iv`, then forwards a child AEAD request with adjusted associated-data length and reduced ciphertext length.

Creation uses `aead_geniv_alloc()`, requires a nonzero IV size that is a multiple of 8 bytes, installs the custom encrypt/decrypt handlers plus the generic geniv init/exit helpers, and increases `cra_ctxsize` to include the salt area.

## Dependencies
The file depends on the generic geniv support (`crypto/internal/geniv.h`), scatterwalk copy helpers, and the AEAD API.

## Integration Points
This template wraps AEAD algorithms, especially `authenc(...)` constructions where authentication occurs after encryption. The file comment explicitly says that assumption is required.

The child AEAD and salt management are delegated to the generic geniv helpers, so this file focuses mainly on request-time IV transformation.

## Risks
The algorithm-specific assumptions are narrow: IV size must be a multiple of 8, authentication must happen after encryption, and the block/IV semantics must match the transform the template expects.

The IV is derived partly from ciphertext copied out of the destination SG, so mistakes in SG layout or associated-data offsets would break both confidentiality and authenticity.

## Test/Build Signals
The module registers the `echainiv` template and exports a `MODULE_ALIAS_CRYPTO("echainiv")`.

Good runtime signals are successful instantiation over compatible AEAD children, correct IV extraction/injection during decrypt/encrypt, and rejection when `cryptlen < ivsize` or IV size is not 8-byte aligned.
