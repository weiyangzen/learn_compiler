# Research: sources/linux/drivers/crypto/chelsio/chcr_crypto.h

## Purpose
This header defines the CHCR crypto-facing context layout, request-state structures, subtype constants, size limits, and helper prototypes used across the Chelsio algorithm implementation. It is the main interface between the generic algorithm logic and the per-request bookkeeping needed for DMA and multi-part offload.

## Important APIs/Data Structures
- Algorithm/subtype constants such as `CRYPTO_ALG_SUB_TYPE_*`, `CHCR_SCMD_*`, `VERIFY_HW`, `VERIFY_SW`, and IV/key-size selectors.
- `struct ablk_ctx`: skcipher transform state, including fallback skcipher, key material, nonce, reverse-round key, and cipher mode.
- `struct chcr_aead_ctx`, `struct chcr_gcm_ctx`, `struct chcr_authenc_ctx`: AEAD transform state covering keys, salt, nonce, auth-mode metadata, GHASH subkey, and decrypt round key for authenc cases.
- `struct chcr_context`: shared transform wrapper storing the selected CHCR device, queue topology, completion, and flexible crypto subcontext.
- Request-state structures: `struct chcr_aead_reqctx`, `struct chcr_ahash_req_ctx`, `struct chcr_skcipher_req_ctx`, and `struct chcr_hctx_per_wr`.
- Scatter-gather helper walkers `struct ulptx_walk` and `struct dsgl_walk`.
- `struct chcr_alg_template`: algorithm registration record used by `chcr_algo.c`.
- Inline accessors `a_ctx()`, `c_ctx()`, and `h_ctx()`.
- Helper prototypes for DMA map/unmap and SG entry encoding functions.

## Control Flow
- Runtime code in `chcr_algo.c` allocates a `struct chcr_context`-based transform context and then uses the inline accessors to reach the right subcontext.
- Request handlers populate the request-state structs with DMA mappings, SG offsets, continuation state, and verification mode.
- The SG walkers are the abstraction used by the WR builder helpers to lay out source and destination lists into Chelsio ULP and DSGL formats.
- AEAD and hash flows rely on the request contexts here to continue multi-WR operations after partial completions.

## Dependencies
- Depends on Linux crypto APIs for aead, skcipher, ahash, scatterwalk, and digest constants.
- Shared with `chcr_algo.c`; the transport side sees only the outer `struct chcr_context` through crypto request cookies and response handling.
- Uses CHCR core definitions indirectly via `struct chcr_dev`.

## Integration Points
- Provides the in-memory contract for all CHCR transform and request objects.
- Defines the helper interfaces that `chcr_algo.c` implements and reuses across cipher/hash/AEAD paths.
- Centralizes subtype encoding so algorithm registration and response-time behavior use the same identifiers.

## Risks
- Flexible-array-based context composition is compact but easy to misuse if `cra_ctxsize` and accessors ever diverge.
- Request contexts include DMA addresses, SG offsets, and fallback request objects; corruption here would cause hard-to-debug data or lifetime issues.
- Queue index fields in request contexts must remain consistent with device topology assigned by `chcr_device_init()`.

## Test/Build Signals
- Build signal: must remain consistent with the `cra_ctxsize` and request-size calculations in `chcr_algo.c`.
- Runtime signal: successful DMA mapping, continuation, and response completion depend on these structures matching actual request handling paths.
- No direct tests exist in the header; issues surface as algorithm registration mismatches, DMA bugs, or invalid continuation state.
