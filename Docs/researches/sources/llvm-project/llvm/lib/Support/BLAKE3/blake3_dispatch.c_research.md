# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_dispatch.c

Source group: `group-006383-559bf379b1db`
Grouped report: `Docs/researches/groups/group-006383-559bf379b1db_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_dispatch.c`
- Purpose: Runtime CPU-feature detection and dispatch layer selecting the best available BLAKE3 backend for the current platform/compiler configuration.
- Important symbols/configuration: `enum cpu_feature` defines `SSE2`, `SSSE3`, `SSE41`, `AVX`, `AVX2`, `AVX512F`, `AVX512VL`, `UNDEFINED`. `g_cpu_features` caches detection results. `BLAKE3_ATOMICS` and `ATOMIC_*` macros choose between C atomics, Windows interlocked ops, or plain ints. Feature probing uses `cpuid`, `cpuidex`, and `xgetbv`.
- Dependencies: Includes `blake3_impl.h` for public/private prototypes and platform macros. On MSVC it uses `Windows.h` and intrinsics; on GCC/Clang it uses inline asm and `<immintrin.h>`.
- Integration role: Central policy point for all public implementation selectors: `blake3_compress_in_place`, `blake3_compress_xof`, `blake3_xof_many`, `blake3_hash_many`, and `blake3_simd_degree`. It also encodes a platform constraint: AVX-512 `xof_many` is disabled on `_WIN32`/`__CYGWIN__`.
- Risks: Detection logic is architecture- and OS-state-sensitive; AVX/AVX-512 are only enabled if both CPUID bits and XCR0 state bits are set. The cache is only conditionally atomic, with an explicit TSAN caveat. Dispatch conditions are asymmetric: `compress_*` checks only `AVX512VL`, while `hash_many` requires both `AVX512F|AVX512VL`, reflecting backend differences that need to stay aligned with actual assembly requirements.
- Study notes: Read this as the contract between portable/intrinsic/assembly backends. The most important behavior is not the hashing itself, but which implementation is reachable under which compile-time macros and runtime CPU states.
