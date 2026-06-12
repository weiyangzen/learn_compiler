# Research: sources/linux/lib/crypto/riscv/chacha.h

## Purpose

`chacha.h` provides the RISC-V architecture hook for ChaCha. It dispatches to the `Zvkb` vector backend when supported and otherwise uses the generic implementation.

## Important APIs and Data Structures

- Static key `use_zvkb` gates vector ChaCha.
- Assembly API: `chacha_zvkb(struct chacha_state *state, const u8 *in, u8 *out, size_t nblocks, int nrounds)`.
- `chacha_crypt_arch()` is the crypto-library override.
- A stack `block_buffer[CHACHA_BLOCK_SIZE]` handles tails smaller than one block.

## Control Flow

`chacha_crypt_arch()` computes full blocks and tail bytes. If `use_zvkb` is disabled or SIMD is unusable, it delegates the whole request to `chacha_crypt_generic()`. Otherwise it enables kernel vector state, processes all full blocks with `chacha_zvkb()`, copies any tail into a 64-byte buffer, encrypts one block in place, copies only the requested tail bytes out, and ends vector use.

## Dependencies

The header depends on RISC-V vector helpers, crypto SIMD usability checks, `riscv_isa_extension_available()`, `riscv_vector_vlen()`, generic ChaCha definitions, and the assembly backend.

## Integration Points

It is included by the common ChaCha library for RISC-V builds. `hchacha_block_arch` is explicitly left mapped to the generic HChaCha implementation.

## Risks

The temporary tail buffer only initializes `tail_bytes` bytes before encrypting a full block; this is acceptable because only those bytes are copied out, but tooling may flag use of uninitialized bytes. Counter updates rely on `chacha_zvkb()` writing back the updated counter after both full-block and tail calls. Vector state must be balanced on all paths.

## Test and Build Signals

Build signals include successful linkage with `chacha_zvkb`. Runtime signals include ChaCha test vectors, tail-length tests from 1 to 63 bytes, generic-vs-vector comparisons, and checks that fallback runs when vector SIMD is unavailable.
