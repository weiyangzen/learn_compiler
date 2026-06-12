# Research: sources/linux/drivers/crypto/caam/caamalg_qi.c

## Purpose

This file implements the CAAM crypto API backend that runs over the QI interface on DPAA 1.x systems. It binds Linux `aead` and `skcipher` transforms to CAAM hardware by managing per-transform contexts, constructing shared descriptors, mapping request scatterlists into QMan/CAAM scatter-gather tables, enqueueing operations to QI, and registering only the algorithms supported by the detected CAAM hardware blocks.

## Important APIs And Data Structures

- Transform metadata:
  - `struct caam_alg_entry` stores class-1/class-2 algorithm selectors plus mode flags such as `rfc3686`, `geniv`, and `nodkp`.
  - `struct caam_aead_alg` and `struct caam_skcipher_alg` wrap Linux crypto algorithm registrations with CAAM-specific metadata and a `registered` bit.
- Per-session context:
  - `struct caam_ctx` holds the selected job ring device, prebuilt encrypt/decrypt shared descriptors, key storage and DMA mapping, auth/cipher `alginfo`, authsize, QI device pointer, lazy-initialized driver contexts, and XTS fallback state.
- Per-request software descriptors:
  - `struct aead_edesc` and `struct skcipher_edesc` cache mapped scatterlist counts, DMA addresses for IV and QMan SG tables, plus the embedded `struct caam_drv_req` submitted to QI.
- Key setup and descriptor setup entry points:
  - AEAD: `aead_setkey()`, `des3_aead_setkey()`, `gcm_setkey()`, `rfc4106_setkey()`, `rfc4543_setkey()`
  - Authsize selection: `aead_setauthsize()`, `gcm_setauthsize()`, `rfc4106_setauthsize()`, `rfc4543_setauthsize()`
  - Skcipher keys: `aes_skcipher_setkey()`, `ctr_skcipher_setkey()`, `rfc3686_skcipher_setkey()`, `des_skcipher_setkey()`, `des3_skcipher_setkey()`, `xts_skcipher_setkey()`
- Request execution:
  - AEAD: `aead_crypt()`, `aead_encrypt()`, `aead_decrypt()`, `ipsec_gcm_encrypt()`, `ipsec_gcm_decrypt()`
  - Skcipher: `skcipher_crypt()`, `skcipher_encrypt()`, `skcipher_decrypt()`
- Lifecycle/registration:
  - `caam_init_common()`, `caam_cra_init()`, `caam_aead_init()`, `caam_exit_common()`, `caam_qi_algapi_init()`, `caam_qi_algapi_exit()`

## Control Flow

The file has four major control-flow layers.

### 1. Transform initialization and key programming

- `caam_cra_init()` and `caam_aead_init()` allocate transform context state through `caam_init_common()`.
- `caam_init_common()` allocates a CAAM job ring, maps the per-context key buffer for DMA, initializes algorithm selector fields, and clears driver-context slots.
- AEAD and skcipher `setkey` handlers validate keys, copy or derive the required key layout into `ctx->key`, sync it for DMA, then call a descriptor setup helper.
- Descriptor setup helpers such as `aead_set_sh_desc()`, `gcm_set_sh_desc()`, `rfc4106_set_sh_desc()`, and `rfc4543_set_sh_desc()` decide whether auth/cipher keys can be inlined based on remaining descriptor-buffer space and then call the exported builders in `caamalg_desc.c`.
- If a hardware driver context already exists, the updated shared descriptor is pushed into it with `caam_drv_ctx_update()`.

### 2. Lazy driver-context creation

- Fast-path request submission calls `get_drv_ctx()` with `ENCRYPT` or `DECRYPT`.
- If the requested `ctx->drv_ctx[type]` is absent, the function takes `ctx->lock`, rechecks, picks the corresponding shared descriptor, and calls `caam_drv_ctx_init()` pinned to the current CPU.
- This defers expensive per-direction QI context creation until the first actual request for that direction.

### 3. Request mapping, enqueue, completion

- `aead_crypt()` and `skcipher_crypt()` first reject requests when `caam_congested` is set.
- They allocate an extended descriptor with `aead_edesc_alloc()` or `skcipher_edesc_alloc()`.
- The allocation helpers:
  - validate source and destination scatterlists with `sg_nents_for_len()`,
  - DMA-map src/dst lists with the correct directionality,
  - copy IV data into DMA-safe memory when needed,
  - build QMan SG tables that describe input and output streams,
  - map the SG table itself,
  - populate the embedded `caam_drv_req` frame descriptor SG entries.
- The request is submitted by `caam_qi_enqueue()`.
- Completion callbacks `aead_done()` and `skcipher_done()` translate CAAM status words via `caam_jr_strstatus()`, unmap all DMA state, free the memcache-backed extended descriptor, and complete the Linux crypto request.
- `skcipher_done()` also copies the post-operation IV back into `req->iv`, matching the Linux crypto API expectation for CBC/CTR chaining semantics.

### 4. Algorithm registration and hardware capability filtering

- Static tables `driver_algs[]` and `driver_aeads[]` enumerate all skcipher and AEAD algorithms this backend can expose.
- `caam_qi_algapi_init()` runs only when QI is present and DPAA2 is not in use.
- It reads CAAM capability registers, derives availability of AES, DES/3DES, and message-digest engines, then skips unsupported algorithms before registration.
- LP hardware limitations are honored, for example by suppressing GCM on AES-LP variants or digest sizes above SHA-256 on MD LP256 blocks.
- Successful registration marks each algorithm entry as `registered`, which `caam_qi_algapi_exit()` later uses to unregister only those actually installed.

## Dependencies

- Local CAAM components:
  - `compat.h`, `ctrl.h`, `regs.h`, `intern.h`, `desc_constr.h`, `error.h`, `sg_sw_qm.h`, `key_gen.h`, `qi.h`, `jr.h`, `caamalg_desc.h`
- Linux crypto framework:
  - `struct aead_alg`, `struct skcipher_alg`, `crypto_aead_*`, `crypto_skcipher_*`, authenc key extraction, GCM/RFC4106 authsize validators, fallback skcipher allocation
- DMA and scatterlist helpers:
  - `dma_map_single()`, `dma_map_sg()`, `sg_nents_for_len()`, QMan SG conversion helpers
- Hardware runtime services:
  - `caam_qi_enqueue()`, `caam_drv_ctx_init()`, `caam_drv_ctx_update()`, `caam_jr_alloc()`, register accessors such as `rd_reg32()`

## Integration Points

- This file is the main consumer of `caamalg_desc.c` shared-descriptor builders.
- It plugs into the Linux crypto API by registering named algorithms like `cbc(aes)`, `gcm(aes)`, `rfc4106(gcm(aes))`, and many `authenc(...)` combinations.
- It integrates with CAAM job-ring allocation and QI request submission infrastructure, so it sits between generic crypto callers and the lower-level CAAM/QMan transport.
- XTS mode integrates with a software or alternate-kernel fallback transform through `CRYPTO_ALG_NEED_FALLBACK`.
- Capability filtering integrates with CAAM controller register layout and therefore depends on detected SEC era and hardware variant.

## Risks

- The file is highly sensitive to scatter-gather length accounting. AEAD paths in particular must keep AAD, IV, payload, tag, and output-length arithmetic aligned with the exact descriptor expectations built in `caamalg_desc.c`.
- Inline-key decisions depend on descriptor length constants from the header and remaining hardware descriptor capacity. If those estimates drift, requests may fail in non-obvious ways.
- XTS handling is split between hardware and fallback paths. The fallback triggers for unsupported key sizes and some older eras, so validation needs to cover both code paths.
- `get_drv_ctx()` lazily publishes driver contexts under a spinlock and stores even error pointers in `ctx->drv_ctx[type]`; that pattern works here because callers check `IS_ERR()`, but it is subtle and easy to misuse during refactoring.
- Congestion handling is shallow: requests return `-EAGAIN` when `caam_congested` is set, pushing retry policy to callers.
- Registration is hardware-capability-dependent. An environment mismatch can make algorithms absent from `/proc/crypto`, which may look like a functional bug when it is actually a feature probe result.

## Test/Build Signals

- Build signals:
  - successful compilation proves the file still matches Linux crypto API signatures, CAAM helper APIs, and descriptor-constructor prototypes.
- Runtime signals:
  - algorithms appear in `/proc/crypto` only when `caam_qi_algapi_init()` passes hardware capability filters and registration succeeds,
  - successful QI enqueue/completion returns `-EINPROGRESS` on submission and a zero completion status in the async callback,
  - CAAM error decoding via `caam_jr_strstatus()` is the primary signal for descriptor/request mismatches.
- High-value test coverage would include:
  - AEAD round trips for GCM, RFC4106, RFC4543, and `authenc` modes,
  - in-place and out-of-place scatterlist requests,
  - zero-length payload/AAD edge cases,
  - XTS fallback-triggering inputs,
  - registration behavior on hardware with reduced AES/MD/DES capabilities.
