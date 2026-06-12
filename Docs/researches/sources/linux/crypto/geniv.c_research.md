# Research: sources/linux/crypto/geniv.c

## Purpose
- Supplies shared helper code for AEAD IV-generator templates such as `seqiv`, separating the generic child-allocation and salt generation logic from template-specific sequencing policy.
- It reduces duplication across IV-generator modules by handling child AEAD delegation, algorithm naming, and request-size propagation in one place.

## Important APIs/Data Structures
- Defines the exported helpers `aead_geniv_alloc()`, `aead_init_geniv()`, and `aead_exit_geniv()`, plus trivial pass-through `setkey` and `setauthsize` callbacks for generated AEAD instances.
- The important data structure is `struct aead_geniv_ctx` from `<crypto/internal/geniv.h>`, which stores the spawned child AEAD and generated salt bytes used by concrete IV-generator implementations.

## Control Flow
- Template code calls `aead_geniv_alloc()` to validate AEAD attributes, grab the named child AEAD, enforce a minimum IV size of 8 bytes, and synthesize `tmpl(child)` algorithm names and base metadata.
- At transform init, `aead_init_geniv()` fills `ctx->salt` from the standard RNG, spawns the child AEAD, and expands the parent request size to include one embedded `struct aead_request` plus the child request state.

## Dependencies
- Relies on internal geniv and RNG helpers, especially `crypto_stdrng_get_bytes()` for per-transform salt generation.
- The child AEAD contract is inherited wholesale, so the helper depends on downstream templates to provide the actual IV sequencing/encryption callbacks after calling these allocation/init functions.

## Integration Points
- Exports generic building blocks to other crypto template modules rather than registering an algorithm on its own.
- The generated instances preserve the child AEAD's blocksize, alignment, IV size, and max authsize so higher-level users see a near-transparent wrapper with only IV management changed.

## Risks
- Salt generation can fail during init, and the helper propagates that failure directly; templates built on top of it need to be prepared for transform allocation failures that are RNG-related rather than algorithm-related.
- Because the helper only enforces a minimal IV-size shape, template-specific misuse of `ctx->salt` or child-request embedding can still introduce nonce reuse bugs outside this file.

## Test/Build Signals
- Build confidence comes from successful linkage of exported symbols used by IV-generator templates.
- There are no local self-tests; effective validation is that downstream IV-generator modules can instantiate wrapped AEADs and produce correct request sizing and key delegation behavior.
