# Research: sources/linux/drivers/crypto/chelsio/chcr_algo.h

## Purpose
This header defines the low-level protocol constants, key-context bit encodings, work-request sizing macros, helper structures, and cryptographic initialization tables used by `chcr_algo.c` when constructing Chelsio firmware crypto requests.

## Important APIs/Data Structures
- Key-context bitfield macros such as `KEY_CONTEXT_*`, `FILL_KEY_CTX_HDR()`, and `FILL_KEY_CRX_HDR()` encode Chelsio hardware key metadata.
- Security CPL and work-request assembly macros such as `FILL_SEC_CPL_*`, `FILL_WR_*`, `FILL_ULPTX_CMD_DEST()`, and `FILL_LEN_PKD()` encapsulate firmware packet formatting.
- Transport sizing helpers like `TRANSHDR_SIZE()`, `CIPHER_TRANSHDR_SIZE()`, `HASH_TRANSHDR_SIZE()`, `CIP_SPACE_LEFT()`, and `HASH_SPACE_LEFT()` define WR capacity arithmetic.
- `struct algo_param`, `struct hash_wr_param`, and `struct cipher_wr_param` carry normalized parameters into WR builders.
- `struct phys_sge_pairs` matches the physical DSGL layout used for receive descriptors.
- Static hash initialization vectors `chcr_sha{1,224,256,384,512}_init` and `copy_hash_init_values()` seed hardware hash state.
- AES helper material includes `aes_sbox`, `round_constant`, and `aes_ks_subword()` for deriving decrypt key schedules.

## Control Flow
- This header does not execute control flow itself, but its macros heavily shape runtime behavior.
- `chcr_algo.c` uses the sizing macros first to decide immediate-vs-SGL payload encoding and whether fallback is required.
- Setkey paths use the key-context macros and AES helpers to precompute hardware-friendly key blobs.
- Hash setup paths use the initialization vectors and `copy_hash_init_values()` to populate request state before the first update/final operation.
- WR builders use the `FILL_*` macros in a fixed order to populate security CPL headers, queue routing fields, and inline key material.

## Dependencies
- Consumed primarily by `chcr_algo.c`.
- Assumes Chelsio firmware/CPL field macros from the transport headers included transitively via `chcr_core.h`.
- Depends on Linux crypto digest and AES constants for digest sizes and key sizes.

## Integration Points
- Acts as the protocol contract between CHCR algorithm code and Chelsio firmware message formats.
- Encodes assumptions shared across skcipher, ahash, and AEAD implementations; changing macro semantics would affect every algorithm registration in `chcr_algo.c`.
- Provides the helper structs passed through request-building code paths rather than exposing standalone callable interfaces.

## Risks
- The header contains dense bitfield composition macros; small mistakes here would be difficult to debug because failures would appear as malformed hardware work requests.
- WR sizing macros are central to fallback decisions. Incorrect formulas could cause buffer overruns, truncated data, or unnecessary software fallback.
- AES key schedule helpers are security-critical support code; errors would specifically impact decrypt or XTS handling.

## Test/Build Signals
- Build signal: this header must stay synchronized with Chelsio transport header definitions and the struct layouts expected by `chcr_algo.c`.
- Runtime signal: correctness is indirectly validated when registered algorithms can form valid WRs, reach firmware, and produce matching crypto results.
- There are no local tests in the header; regressions would surface through compile failures, malformed packet logs, or data/authentication mismatches at runtime.
