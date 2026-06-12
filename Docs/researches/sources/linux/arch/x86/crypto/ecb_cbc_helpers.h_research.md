# Research: sources/linux/arch/x86/crypto/ecb_cbc_helpers.h

## Purpose
This header provides macro-based ECB/CBC skcipher walk templates for x86 crypto glue code. Its main goal is to avoid indirect calls and retpoline overhead while centralizing common scatterwalk, FPU, and in-place CBC handling.

## Important APIs and Data Structures
- Walk lifecycle macros: `ECB_WALK_START`, `CBC_WALK_START`, `ECB_WALK_END`, `CBC_WALK_END`.
- Block execution macros: `ECB_BLOCK`, `CBC_ENC_BLOCK`, `CBC_DEC_BLOCK`, `ECB_WALK_ADVANCE`.
- Uses `struct skcipher_walk` from `crypto/internal/skcipher.h`.
- Uses `kernel_fpu_begin()` and `kernel_fpu_end()` from `asm/fpu/api.h`.
- Creates a per-walk temporary block buffer `buf[(bsize)]` for in-place CBC decrypt IV preservation.

## Control Flow
- `ECB_WALK_START` initializes a skcipher walk, computes whether the current chunk is large enough to justify entering FPU mode, and exposes `ctx`, `src`, `dst`, `nbytes`, and `walk` to the caller’s macro body.
- `ECB_BLOCK` conditionally exits FPU mode before smaller fallback blocks, then repeatedly invokes the selected function while enough data remains.
- `CBC_ENC_BLOCK` serially XORs plaintext with the IV/current chaining value, encrypts in place, and updates `walk.iv`.
- `CBC_DEC_BLOCK` preserves the last ciphertext block when source and destination alias, decrypts blocks, XORs with the current IV, then updates `walk.iv` to the next chaining value.
- `ECB_WALK_END` closes any active FPU section and advances the scatterwalk.

## Dependencies
- Linux skcipher walker interface.
- Crypto helpers `crypto_xor_cpy` and `crypto_xor`.
- Architecture-specific kernel FPU state management.

## Integration Points
- Included by multiple x86 cipher glue modules: CAST5, CAST6, Serpent, and Twofish wrappers in this subset.
- Establishes a contract that the caller provides compatible `ctx` signatures and block functions.
- Encodes the FPU-threshold policy with the `fpu_blocks` parameter, including `-1` meaning never enter FPU mode.

## Risks
- These are macros, not functions, so they depend on caller scope and type correctness; debugging expansion issues is harder.
- Incorrect `fpu_blocks` values can cause unnecessary FPU transitions or leave vector fast paths unused.
- In-place CBC decrypt safety relies on the temporary IV preservation logic being used exactly as intended.

## Test/Build Signals
- Build-time signal is successful preprocessing/compilation across all consumers.
- Functional tests should focus on in-place CBC decrypt, scatterlist boundaries, and mixed bulk/tail transitions that force `kernel_fpu_end()` before scalar cleanup.
- Performance tests should compare thresholds where FPU mode begins versus scalar-only paths.
