# Research: sources/linux/drivers/crypto/nx/nx-aes-xcbc.c

## Purpose
Implements the NX-backed AES-XCBC MAC shash algorithm, including explicit handling for the zero-length RFC 3566 case that hardware cannot process directly.

## Important APIs/Data Structures
- `struct xcbc_state`: stores the intermediate chaining value between update and finalization.
- `nx_xcbc_set_key()`: accepts only AES-128 and stores the XCBC key.
- `nx_xcbc_empty()`: emulates the zero-length XCBC procedure by temporarily switching to ECB mode to derive K1/K3 and the final tag.
- `nx_xcbc_update()` / `nx_xcbc_finup()`: block-processing and finalization logic.
- `nx_crypto_ctx_aes_xcbc_init2()`: secondary init wrapper that also calls `nx_ctx_init()` and sets mode/key size.
- `struct shash_alg nx_shash_aes_xcbc_alg`: crypto registration.

## Control Flow
- Transform init allocates a generic NX shash context, initializes function code `HCOP_FC_AES`, sets AES-128 key size, and switches the CPB to `NX_MODE_AES_XCBC_MAC`.
- `update()` seeds `out_cv_mac` with the current state, marks the operation as intermediate/continuation, processes full blocks through `nx_hcall_sync()`, and returns the remaining partial-byte count for the caller to carry.
- `finup()` either handles the zero-length special case through `nx_xcbc_empty()` or sends the final partial block to hardware with `NX_FDM_INTERMEDIATE` cleared, then copies out the returned MAC.

## Dependencies
- NX scatterlist/hcall helpers from `nx.c`.
- AES constants and shash API.

## Integration Points
- Registered by `nx.c` when OF properties indicate support for `NX_MODE_AES_XCBC_MAC`.
- Shares the same generic `struct nx_crypto_ctx` memory model as AES/SHA algorithms.

## Risks
- The zero-length path temporarily mutates mode and key storage; incorrect restoration would poison subsequent operations on the transform.
- `update()` assumes block-only processing and returns leftover bytes instead of buffering internally, so misuse by callers or framework regressions would be visible quickly.

## Test/Build Signals
- Built into `nx-crypto.o` and exposed as `xcbc(aes)`.
- Important runtime signals are zero-length MAC behavior, partial-update/final flows, and correct `CRYPTO_AHASH_ALG_FINAL_NONZERO` semantics.
