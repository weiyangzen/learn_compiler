# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx2_x86-64_windows_gnu.S

Source group: `group-006381-8742bf309511`
Grouped report: `Docs/researches/groups/group-006381-8742bf309511_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx2_x86-64_windows_gnu.S`
- Purpose: GNU-style x86-64 Windows assembly implementation of `blake3_hash_many_avx2`, optimized for AVX2 and specialized for batching BLAKE3 compression across 8 inputs at a time, with scalarized fallback paths for 4, 2, and 1 remaining inputs.
- Exported symbols: `_blake3_hash_many_avx2` and `blake3_hash_many_avx2`. The file includes `llvm_blake3_prefix.h`, so naming/prefixing is part of LLVM’s symbol integration strategy.
- Calling/ABI details: Prologue saves Windows callee-saved GPRs and XMM6-XMM15, aligns the stack to 64 bytes, and restores with `vzeroupper` before return. Arguments are remapped from Windows x64 register order (`rcx`, `rdx`, `r8`, `r9` plus stack args).
- Core configuration/state: `.rdata` defines vector constants `ADD0`, `ADD1`, `BLAKE3_IV_*`, `BLAKE3_BLOCK_LEN`, `ROT16`, `ROT8`, `CMP_MSB_MASK`, and scalar `BLAKE3_IV`. The code builds vectorized counters from the 64-bit counter plus an increment mask derived from a byte flag.
- Main algorithm structure: The `cmp rsi, 8` path enters an 8-way outer loop. It loads 8 input pointers, transposes message words into SIMD-friendly layout with `vunpck*`/`vshufps`, performs the fully unrolled 7-round BLAKE3 compression schedule using `vpaddd`, `vpxor`, `vpshufb`, shifts, and rotates, then re-transposes/stores 8 chaining values to the output buffer.
- Tail handling: Label `3:` contains reduced-width implementations for `rsi & 4`, then `rsi & 2`, then `rsi & 1`, reusing the same counter/flag machinery but with narrower vector widths and smaller output strides.
- Dependencies/integration role: This is one platform-specific backend for LLVM’s vendored BLAKE3 support. It depends on external calling code to pass input pointer arrays, key/state words, block count, flags, counter, increment mode, and output buffer in the exact ABI layout implied by stack offsets.
- Risks: Extremely brittle to ABI mismatches, stack-layout changes, or symbol-prefix drift. Maintenance risk is high because the round schedule and transpose logic are handwritten and deeply unrolled. Correctness also depends on AVX2 availability and on preserving `vzeroupper` to avoid AVX-SSE transition penalties.
- Study notes: Track the function in three layers: prologue/argument unpack, 8-way hot loop, then 4/2/1 tail paths. The `.rdata` constants map directly to rotation constants, IV words, block length, and counter-lane generation used throughout the round code.
