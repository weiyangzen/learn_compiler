# Research: sources/linux/drivers/crypto/caam/caamalg.c

## Purpose
`caamalg.c` is the CAAM job-ring Crypto API implementation for symmetric ciphers and AEAD algorithms. It registers a large family of skcipher and AEAD transforms, builds CAAM shared descriptors and per-request job descriptors, manages DMA mappings for scatter-gather requests, and bridges asynchronous CAAM completions into the Linux crypto engine and Crypto API completion model.

## Important APIs/data structures
- Algorithm metadata:
  - `struct caam_alg_entry`
  - `struct caam_aead_alg`
  - `struct caam_skcipher_alg`
- Per-transform state in `struct caam_ctx`, which stores shared descriptors, key material, DMA addresses, algorithm info, authsize, XTS fallback state, and protected-key/blob state.
- Per-request state:
  - `struct caam_skcipher_req_ctx`
  - `struct caam_aead_req_ctx`
  - `struct aead_edesc`
  - `struct skcipher_edesc`
- Shared-descriptor builders:
  - `aead_null_set_sh_desc()`
  - `aead_set_sh_desc()`
  - `gcm_set_sh_desc()`
  - `rfc4106_set_sh_desc()`
  - `rfc4543_set_sh_desc()`
  - `chachapoly_set_sh_desc()`
  - `skcipher_setkey()` and specialized setkey wrappers
- Request/job construction and submission:
  - `init_aead_job()`, `init_gcm_job()`, `init_chachapoly_job()`, `init_authenc_job()`, `init_skcipher_job()`
  - `aead_edesc_alloc()`, `skcipher_edesc_alloc()`
  - `aead_enqueue_req()`, `aead_do_one_req()`, `skcipher_do_one_req()`
  - `aead_crypt()`, `gcm_crypt()`, `chachapoly_crypt()`, `skcipher_crypt()`
- Completion/unmap path:
  - `caam_unmap()`
  - `aead_unmap()`
  - `skcipher_unmap()`
  - `aead_crypt_done()`
  - `skcipher_crypt_done()`
- Registration lifecycle:
  - `caam_init_common()`
  - `caam_cra_init()`
  - `caam_aead_init()`
  - `caam_exit_common()`
  - `caam_algapi_init()`
  - `caam_algapi_exit()`

## Control flow
The file has two major phases: transform setup and per-request execution.

At transform setup time, `caam_algapi_init()` probes CAAM hardware capabilities from controller registers, filters the static `driver_algs[]` and `driver_aeads[]` tables against available AES/DES/MD/Chacha/Poly1305 support, initializes algorithm metadata, and registers supported transforms with the crypto engine. When a transform instance is created, `caam_cra_init()` or `caam_aead_init()` allocates a CAAM job ring, maps the shared-descriptor/key area in `struct caam_ctx`, and prepares request-context sizing. XTS additionally allocates a software fallback transform.

Setkey handlers then populate `ctx->key`, `ctx->adata`, and `ctx->cdata` and build shared descriptors. The AEAD path has multiple specialized builders for authenc, GCM, RFC4106, RFC4543, null cipher, and ChaCha20-Poly1305. These builders decide whether keys can be inlined into the descriptor buffer or must be referenced by DMA, whether derived key protocol (DKP) can be used, and whether IV generation or RFC-specific nonce placement is needed. The skcipher path similarly emits shared descriptors for AES/DES/3DES/CTR/RFC3686/XTS or configures protected-key/blob handling.

At request time, `aead_edesc_alloc()` and `skcipher_edesc_alloc()` compute scatter-gather lengths, DMA-map source and destination buffers, allocate a software-extended descriptor object, and if needed build SEC4 SG tables and DMA-safe IV storage. `init_*_job()` then emits the CAAM job descriptor, either by referencing a prebuilt shared descriptor or by composing special protected-blob chaining. Requests are submitted either directly to `caam_jr_enqueue()` or through the crypto engine if backlog handling is requested.

Completion callbacks translate CAAM status with `caam_jr_strstatus()`, unmap all DMA resources, update IV state for skcipher chaining modes, free the extended descriptor, and complete the Crypto API request either directly or through `crypto_finalize_*_request()` when a backlog request had been handed to the engine.

## Dependencies
- Internal CAAM headers: `compat.h`, `regs.h`, `intern.h`, `desc_constr.h`, `jr.h`, `error.h`, `sg_sw_sec4.h`, `key_gen.h`, and `caamalg_desc.h`.
- Linux crypto internals: AEAD, skcipher, crypto engine, XTS helpers, RFC-specific helpers, and fallback transform APIs.
- Kernel DMA mapping, scatterlist, device, slab, and module infrastructure.
- Public CAAM protected-key definitions from `<soc/fsl/caam-blob.h>` and `<keys/trusted-type.h>`.

## Integration points
- Built into the CAAM job-ring module when `CONFIG_CRYPTO_DEV_FSL_CAAM_CRYPTO_API` is enabled.
- Registers many Crypto API names and driver names, making it the primary symmetric-crypto offload surface for CAAM job-ring deployments.
- Consumes descriptor-construction helpers from `caamalg_desc.o` and key-generation helpers from `key_gen.o`.
- Uses the crypto engine to handle backlogged requests while still bypassing it for immediate submissions when possible.
- Protected-key support integrates blob-derived or wrapped keys into otherwise normal skcipher flows.

## Risks
- The file is highly stateful and performance-driven. Descriptor sizing, inlined key decisions, DMA direction choices, and SG-table padding are all interdependent and easy to break with local edits.
- Error handling is distributed across allocation, DMA mapping, enqueue, and completion paths; mismatches can leak mappings or double-free extended descriptors.
- XTS has explicit hardware-era and key-size fallbacks, so correctness depends on both CAAM capability probing and runtime IV inspection.
- Protected-key/blob mode overlays an extra descriptor on top of the normal skcipher flow, increasing complexity and cleanup burden.
- Registration filtering in `caam_algapi_init()` means supported algorithm sets vary by hardware generation; assumptions from one SoC may fail silently on another because algorithms are simply not registered.

## Test/build signals
- Build inclusion depends on `CONFIG_CRYPTO_DEV_FSL_CAAM_CRYPTO_API` and the job-ring backend.
- The file contains extensive `dev_dbg()` and `print_hex_dump_debug()` instrumentation for keys, descriptors, IVs, SG tables, and output IV updates under debug builds.
- Many setkey functions validate inputs early with standard helpers such as `aes_check_keylen()`, `xts_verify_key()`, `crypto_gcm_check_authsize()`, and `crypto_rfc4106_check_authsize()`, giving strong runtime failure signals.
- Successful `crypto_engine_register_*()` calls in `caam_algapi_init()` are the core build/runtime signal that offloaded algorithms are available on the running hardware.
