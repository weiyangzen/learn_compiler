# Research: sources/linux/drivers/crypto/nx/nx-sha256.c

## Purpose
Implements the NX-backed SHA-256 shash algorithm using the shared NX synchronous hypervisor call path.

## Important APIs/Data Structures
- `struct sha256_state_be`: exported/imported hash state in big-endian digest format plus byte count.
- `nx_crypto_ctx_sha256_init()`: allocates/initializes the generic NX SHA context and sets digest size metadata.
- `nx_sha256_init()`, `nx_sha256_update()`, `nx_sha256_finup()`: hash lifecycle callbacks.
- `nx_sha256_export()` / `nx_sha256_import()`: transform state marshaling.
- `struct shash_alg nx_shash_sha256_alg`: crypto registration descriptor.

## Control Flow
- Transform init allocates the generic NX context through `nx_crypto_ctx_sha_init()`, sets function code `HCOP_FC_SHA`, selects the SHA-256 property slot, and programs `NX_DS_SHA256`.
- `update()` copies the current digest state into the CPB, marks the request as intermediate/continuation, processes full blocks through repeated `nx_hcall_sync()` calls, and returns the leftover byte count to the caller.
- `finup()` clears the intermediate flag, writes the final bit length, maps the final data and output digest through NX scatterlists, submits the operation, and copies the digest back to the caller.
- Export/import translate between CPU-endian saved state and the big-endian state expected by hardware.

## Dependencies
- Shared NX context/scatterlist helpers from `nx.c`.
- SHA constants from `<crypto/sha2.h>`.
- Unaligned-access helpers for export/import compatibility.

## Integration Points
- Registered by `nx.c` as `sha256` / `sha256-nx` when OF properties for `NX_FC_SHA` and `NX_MODE_SHA` indicate SHA-256 support.
- Shares global NX statistics counters via `nx_ctx->stats`.

## Risks
- The shash implementation is block-only and relies on framework behavior for leftover buffering semantics.
- Incorrect message bit-length accounting would only show up on finalization or on very large messages.

## Test/Build Signals
- Built into `nx-crypto.o` with encryption support enabled.
- Registration is gated by SHA-specific OF property validation in `nx.c`.
- Good runtime signals are export/import round trips and long-message hashing where `update()` is invoked multiple times.
