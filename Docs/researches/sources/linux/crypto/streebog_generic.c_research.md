# Research: sources/linux/crypto/streebog_generic.c

## Purpose
`streebog_generic.c` implements the generic Streebog hash function (GOST R 34.11-2012) and registers both the 256-bit and 512-bit variants as `shash` algorithms. It contains the full compression function, internal tables, and finalization logic rather than wrapping an external library.

## Important APIs And Data Structures
- Large immutable tables: `C[12]` round constants and `Ax[8][256]` precomputed transform tables.
- Core transform helpers: `streebog_xor()`, `streebog_xlps()`, `streebog_round()`, `streebog_add512()`, `streebog_g()`.
- Hash-stage helpers: `streebog_stage2()` for full 512-bit blocks and `streebog_stage3()` for the final padded block plus checksum finalization.
- `shash` callbacks: `streebog_init()`, `streebog_update()`, `streebog_finup()`.
- `struct streebog_state`: request-private state holding chaining value `h`, processed-length accumulator `N`, checksum `Sigma`, and final `hash`.
- `algs[2]`: the paired `struct shash_alg` registrations for `streebog256` and `streebog512`.

## Control Flow
Initialization zeroes the full state and sets the initial chaining value to all `0x01` words only for the 256-bit variant, matching the algorithm specification. Streaming updates are block-oriented: `streebog_update()` repeatedly processes complete 64-byte blocks via `streebog_stage2()` and returns the residual byte count rather than consuming the tail itself. That behavior is intentional because both registered algorithms are marked `CRYPTO_AHASH_ALG_BLOCK_ONLY`, so the `shash` core in `shash.c` buffers leftover bytes outside this driver.

Each full block passes through `streebog_stage2()`, which copies the input into a 512-bit message block, applies the compression function `streebog_g()`, increments the processed-bit count `N` by 512 bits, and accumulates the checksum `Sigma`.

Finalization happens in `streebog_finup()`, which calls `streebog_stage3()` on the final partial block. Stage 3 builds the padded terminal block, incorporates the true bit length, finalizes `N` and `Sigma`, then runs the two mandated final compression steps against zero with `N` and `Sigma`. The digest extraction differs by variant: `streebog256` returns the upper half of the final state, while `streebog512` returns the full 512 bits.

## Dependencies
- `crypto/internal/hash.h` for `shash` registration.
- `<crypto/streebog.h>` for state structure and public constants like block and digest sizes.
- Kernel helpers for endianness, zeroing, and module lifecycle.

## Integration Points
- The file plugs directly into the `shash` core and depends on `CRYPTO_AHASH_ALG_BLOCK_ONLY` handling in `shash.c` for residual-byte buffering.
- Crypto users can allocate either `streebog256` or `streebog512`, each backed by the same implementation with digest-size-dependent initialization and output.
- `tcrypt.c` explicitly benchmarks both `streebog256` and `streebog512`, so this file is visible in the in-tree crypto test harness.

## Risks
- The implementation is table-heavy and performance-sensitive; accidental table corruption or endianness mistakes would silently break all outputs.
- Returning a residual length from `streebog_update()` relies on the `block_only` contract. Using these callbacks outside the intended `shash` core semantics would be incorrect.
- The checksum/length accumulation and final two compression passes are easy places for off-by-one or padding bugs, especially when handling empty or near-block-length messages.

## Test/Build Signals
- Build signals: the paired registration via `crypto_register_shashes()` should either fully succeed or fully fail.
- Runtime coverage should include empty message, exact-block, and non-block-aligned known-answer tests for both digest sizes.
- Because the algorithm is block-only, testing should also cover `shash` core buffering behavior rather than only full-block direct updates.
