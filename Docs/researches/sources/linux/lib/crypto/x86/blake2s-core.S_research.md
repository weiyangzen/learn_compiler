# Research: sources/linux/lib/crypto/x86/blake2s-core.S

## Purpose
This assembly file implements accelerated BLAKE2s compression for x86_64 using SSSE3 and AVX512VL/F/BW-capable instruction sets. It processes one or more 64-byte blocks and updates the first fields of `struct blake2s_ctx`.

## Important APIs/Data Structures
Exported symbols are `blake2s_compress_ssse3()` and `blake2s_compress_avx512()`. Both consume `struct blake2s_ctx *ctx`, `const u8 *data`, `size_t nblocks`, and `u32 inc`. The implementation uses BLAKE2s IV constants, rotate shuffle masks, and sigma permutations in read-only constant sections. Only `ctx->h[8]`, `ctx->t[2]`, and `ctx->f[2]` are accessed.

## Control Flow
Each function loads the current hash state, counter/finalization words, and constants. The main loop processes one 64-byte block at a time, increments the counter by `inc`, initializes the internal `v` state, performs 10 BLAKE2s rounds using sigma-selected message words, then folds `v[0..15]` back into `h[0..7]`. The AVX512 path uses vector permutes and rotate instructions for a denser round loop and calls `vzeroupper` before return.

## Dependencies
The file depends on `<linux/linkage.h>`, x86_64 ABI registers, SSSE3 `pshufb`, and AVX512 instructions in the AVX512 entry. It assumes the C dispatcher has selected an implementation only when the relevant CPU features and xstate support are available and the kernel FPU context is active.

## Integration Points
`x86/blake2s.h` declares these symbols and dispatches to them from the architecture-specific `blake2s_compress()` hook. The generic BLAKE2s implementation owns padding, finalization, and higher-level hash API behavior.

## Risks
The assembly accesses only a prefix of `struct blake2s_ctx`; any layout change must preserve those offsets or update the code. Counter increment semantics depend on `inc`, so callers must pass the per-block byte increment expected by BLAKE2s. AVX512 dispatch must ensure xfeatures are enabled, not just CPUID feature bits.

## Test/Build Signals
Assembler success validates instruction availability under the build configuration. Runtime BLAKE2s known-answer tests should catch state, sigma, counter, and final-block errors. Missing `vzeroupper`-style cleanup would more likely appear as performance or state-transition issues.
