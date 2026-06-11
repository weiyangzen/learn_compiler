# Research: sources/llvm-project/llvm/lib/Support/xxhash.cpp

Source group: `group-006395-d9a58b18f17a`
Grouped report: `Docs/researches/groups/group-006395-d9a58b18f17a_research.md`

## `sources/llvm-project/llvm/lib/Support/xxhash.cpp`
- Purpose: LLVM-local implementation of xxHash XXH3 64-bit and 128-bit hashing, with scalar and ARM NEON long-input paths.
- Important symbols/constants: prime tables (`PRIME32_*`, `PRIME64_*`, `PRIME_MX*`), `kSecret`, short-length helpers (`XXH3_len_*`), vector/scalar accumulation (`XXH3_accumulate_512_*`, `XXH3_scrambleAcc_*`), and public entry points `llvm::xxh3_64bits` / `llvm::xxh3_128bits`.
- Dependencies: `llvm/Support/xxhash.h`, `Compiler.h` for attributes/branch hints, `Endian.h` for little-endian loads and `byteswap`; optional `<arm_neon.h>` when `LLVM_XXH_USE_NEON`.
- Integration role: provides deterministic fast hashing in LLVM Support without external library linkage. The public API dispatches strictly by input length into specialized routines, then to block/stripe accumulators for long inputs.
- Portability/configuration: selects NEON only on little-endian AArch64/ARM64 unless overridden. Wide multiply uses `__uint128_t`, MSVC intrinsics (`_umul128`, `__umulh`), or scalar fallbacks.
- Risks/study notes: correctness depends on exact constants and byte-order loads. The file intentionally preserves upstream algorithm structure for compatibility/stability; “last stripe” offsets, secret offsets, and mid-size loop bounds are high-value review points because small deviations silently change hashes.
