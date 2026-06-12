# Research: sources/linux/drivers/crypto/allwinner/sun8i-ss/sun8i-ss.h

## Purpose
Shared header for the Allwinner SecuritySystem driver. It defines register addresses, algorithm and mode IDs, per-flow scratch-buffer structures, request/TFM contexts for cipher/hash/RNG code, and the prototypes that connect the core, cipher, hash, and PRNG translation units.

## Important APIs/Data Structures
- Hardware constants such as `SS_CTL_REG`, `SS_INT_*`, `SS_ALG_*`, `SS_FLOW*`, `PRNG_DATA_SIZE`, and `MAX_PAD_SIZE`.
- `struct ss_variant`: per-SoC capability table used during registration.
- `struct sun8i_ss_flow`: one engine lane plus shared IV buffers, backup IV, padding buffer, and hash result buffer.
- `struct sun8i_cipher_req_ctx`, `struct sun8i_cipher_tfm_ctx`, `struct sun8i_ss_hash_tfm_ctx`, and `struct sun8i_ss_hash_reqctx`: the request/TFM state layout relied on by the operation files.
- `struct sun8i_ss_alg_template`: per-algorithm metadata and debug counters.

## Control Flow
The header sets up the driver's execution model rather than implementing it. Core code allocates `sun8i_ss_flow` scratch areas defined here, cipher/hash request handlers fill the SG arrays from these contexts, and optional PRNG/hash files export the prototypes declared at the end. The note that `fallback_req` must remain last in request contexts is especially important for request-size calculations.

## Dependencies
Pulls in Crypto API headers for AES/DES/hash/RNG support plus kernel debugfs and atomic types. Every `sun8i-ss` source file in this work item depends on it.

## Integration Points
- Shapes `cra_ctxsize` and request-size allocations in the Crypto API registrations.
- Binds the feature files to the core via shared prototypes and struct layouts.
- Supplies debug stats fields that are rendered by the core debugfs implementation.

## Risks
This is layout-sensitive driver glue. Changing scratch-buffer ownership or request-struct ordering would break multiple files. `MAX_SG`, `MAXFLOW`, and `MAX_PAD_SIZE` are hard limits assumed by fallback screening and by the core allocator; inconsistent edits would create hidden memory or hardware overruns.

## Test/Build Signals
Header correctness is exercised indirectly through all `sun8i-ss` objects compiling and linking together. Runtime signals include consistent debugfs stats, correct flow-count assumptions, and successful registration of only the features compiled and supported by the active variant.
