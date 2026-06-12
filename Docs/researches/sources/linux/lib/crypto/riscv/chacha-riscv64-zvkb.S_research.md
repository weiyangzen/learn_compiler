# Research: sources/linux/lib/crypto/riscv/chacha-riscv64-zvkb.S

## Purpose

`chacha-riscv64-zvkb.S` implements a RISC-V vector ChaCha backend using the `Zvkb` bit-manipulation crypto extension. It processes a vector-length-dependent number of 64-byte ChaCha blocks per loop.

## Important APIs and Data Structures

- Exported symbol: `chacha_zvkb(struct chacha_state *state, const u8 *in, u8 *out, size_t nblocks, int nrounds)`.
- Scalar registers hold constants, key words, counter, nonce, pointers, and loop counters.
- Vector registers `v0` through `v15` hold the state words across multiple blocks; `v16` through `v31` hold loaded input/output words.
- Macro `chacha_round` implements the quarter-round operation with vector add, xor, and rotate instructions.

## Control Flow

The function saves callee-saved registers, loads the ChaCha state, and enters a block loop. `vsetvli` chooses how many blocks fit in the current vector length. It broadcasts state words, uses `vid.v` to create per-block counters, runs the requested number of double rounds, adds the original state, XORs with segmented input loads, stores segmented output, advances pointers/counter by the processed vector length, and repeats. It writes the updated counter back before returning.

## Dependencies

The file requires RV64I, RISC-V V with VLEN >= 128, `Zvkb`, Linux linkage macros, and a caller that has enabled kernel vector state.

## Integration Points

`riscv/chacha.h` declares `chacha_zvkb()` and calls it for full blocks and a copied tail block under `kernel_vector_begin()`.

## Risks

The state uses the RFC7539 32-bit counter in `state->x[12]`; overflow behavior must match generic ChaCha. The tail path in C relies on this function processing exactly one copied block. Segmented loads/stores assume block stride and pointer updates remain consistent with `VL`.

## Test and Build Signals

Build signals include assembler support for `+zvkb`. Runtime signals include ChaCha20 known-answer tests, random generic-vs-vector comparisons over many lengths and vector lengths, counter continuation tests, and tail-byte coverage.
