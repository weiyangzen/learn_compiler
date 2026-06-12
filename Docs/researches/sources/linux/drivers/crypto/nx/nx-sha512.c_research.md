# Research: sources/linux/drivers/crypto/nx/nx-sha512.c

## Purpose
Implements the NX-backed SHA-512 shash algorithm, mirroring the SHA-256 flow but with 512-bit state and 128-bit message-length accounting.

## Important APIs/Data Structures
- `struct sha512_state_be`: big-endian digest state plus two-word byte counter.
- `nx_crypto_ctx_sha512_init()`: generic NX SHA init wrapper that selects `NX_DS_SHA512`.
- `nx_sha512_init()`, `nx_sha512_update()`, `nx_sha512_finup()`: core shash callbacks.
- `nx_sha512_export()` / `nx_sha512_import()`: serialize and restore state.
- `struct shash_alg nx_shash_sha512_alg`: algorithm registration.

## Control Flow
- Init allocates the generic NX SHA context and selects the SHA-512 capability slot.
- `update()` processes full SHA-512 blocks, feeding the current digest state into `input_partial_digest` and copying the returned digest state back into the software context after each hardware call.
- `finup()` computes high/low bit-length fields, submits the final chunk, updates statistics, and copies the final digest to the caller.
- Export/import preserve the full digest state and the two-part byte counter.

## Dependencies
- NX synchronous hcall infrastructure from `nx.c`.
- SHA-512 constants and unaligned helpers from the crypto core.

## Integration Points
- Registered by `nx.c` as `sha512` / `sha512-nx` when device-tree properties indicate support.
- Uses the shared NX statistics structure for operation and byte counters.

## Risks
- Count overflow handling is explicit via `count[0]`/`count[1]`; regressions here would only appear on very large inputs.
- As with SHA-256, correctness depends on the framework’s block-only shash semantics and on exact CPB field layout.

## Test/Build Signals
- Built into `nx-crypto.o`.
- Runtime registration depends on property validation for the SHA mode.
- Important verification points are export/import state fidelity and large multi-update messages crossing the 64-bit low-counter boundary.
