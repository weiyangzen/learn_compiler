# Research: sources/linux/crypto/skcipher.h

## Purpose
`skcipher.h` is a small local internal header for the crypto core’s skcipher implementation. It exposes the bridge functions used by `skcipher.c` for legacy lskcipher-backed operation and shares the common skcipher algorithm preparation prototype with other local crypto-core files.

## Important APIs And Data Structures
- `crypto_lskcipher_encrypt_sg(struct skcipher_request *req)`
- `crypto_lskcipher_decrypt_sg(struct skcipher_request *req)`
- `crypto_init_lskcipher_ops_sg(struct crypto_tfm *tfm)`
- `skcipher_prepare_alg_common(struct skcipher_alg_common *alg)`

The header itself defines no new structs; it imports the relevant skcipher types from `<crypto/internal/skcipher.h>` and shared crypto-core declarations from `"internal.h"`.

## Control Flow
This header does not own runtime control flow directly. Its role is to let `skcipher.c` and any sibling implementation files call the legacy-scatterlist bridge functions without exposing them publicly through installed kernel headers. `skcipher_prepare_alg_common()` is the one shared algorithm-validation helper whose implementation lives in `skcipher.c` but whose declaration is needed elsewhere in the local crypto subsystem.

## Dependencies
- `<crypto/internal/skcipher.h>` for internal skcipher request and algorithm types.
- `"internal.h"` for local shared crypto-core declarations.

## Integration Points
- `sources/linux/crypto/skcipher.c` includes this header and provides all declared implementations.
- Any local crypto-core file that needs to prepare a `struct skcipher_alg_common` or initialize legacy skcipher SG ops can include this header without depending on the public installed API.

## Risks
- Because the header is intentionally minimal and local-only, any signature drift between declarations here and implementations in `skcipher.c` will only be caught at compile time.
- The naming makes clear these are internal helpers; exposing this header outside the local crypto core would create a fragile dependency on legacy wrapper internals.

## Test/Build Signals
- Build signal is straightforward: if the local skcipher core or its legacy bridge changes, this header must stay synchronized or compilation/linking fails.
- There are no standalone runtime signals from this header; coverage comes indirectly from exercising the functions declared here.
