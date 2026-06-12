# Research: sources/linux/drivers/crypto/nx/nx-aes-ctr.c

## Purpose
Implements the NX-backed RFC3686 AES-CTR skcipher mode for the Power Nest accelerator.

## Important APIs/Data Structures
- `ctr_aes_nx_set_key()`: sets CPB mode to `NX_MODE_AES_CTR`, chooses 128/192/256-bit property slot, and stores key material.
- `ctr3686_aes_nx_set_key()`: extracts the RFC3686 nonce suffix from the caller key.
- `ctr_aes_nx_crypt()`: common loop that builds scatterlists, executes NX operations, and advances the IV/counter state.
- `struct skcipher_alg nx_ctr3686_aes_alg`: registration metadata.
- Uses `nx_ctx->priv.ctr.nonce` to persist the RFC3686 nonce.

## Control Flow
- `setkey` separates the nonce from the AES key for RFC3686 and initializes the underlying CTR mode CPB.
- `ctr3686_aes_nx_crypt()` assembles the runtime IV as `[nonce][request iv][counter=1]` and delegates to `ctr_aes_nx_crypt()`.
- The shared crypt loop repeatedly calls `nx_build_sg_lists()` and `nx_hcall_sync()` until all requested bytes are processed, updating the local IV from the returned chaining value.

## Dependencies
- NX core helpers in `nx.c` and CPB layout in `nx_csbcpb.h`.
- Linux CTR definitions from `<crypto/ctr.h>`.

## Integration Points
- Registered by `nx.c` only for `rfc3686(ctr(aes))`, not generic `ctr(aes)`.
- Consumes `struct nx_crypto_ctx` request-independent nonce storage declared in `nx.h`.

## Risks
- The runtime IV is local rather than written back to `req->iv`, which is correct for RFC3686 callers but differs from CBC behavior and is worth noting in integration tests.
- Any mismatch between returned chaining state field use and CTR hardware semantics would cause counter drift.

## Test/Build Signals
- Compiled into `nx-crypto.o` with encryption support enabled.
- Runtime registration requires OF support for `NX_MODE_AES_CTR`.
- No local tests; strongest signal is correct RFC3686 interoperability across chunked requests.
