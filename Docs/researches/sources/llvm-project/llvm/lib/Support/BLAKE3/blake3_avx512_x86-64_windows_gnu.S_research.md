# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx512_x86-64_windows_gnu.S

Source group: `group-006382-74b6d1e93c52`
Grouped report: `Docs/researches/groups/group-006382-74b6d1e93c52_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx512_x86-64_windows_gnu.S`

- Purpose: Windows GNU assembler variant of the same AVX-512 BLAKE3 backend, implementing `blake3_hash_many_avx512`, `blake3_compress_in_place_avx512`, and `blake3_compress_xof_avx512`.
- Configuration and ABI details:
  - Includes `llvm_blake3_prefix.h`, uses Intel syntax, exports symbols with and without leading underscores.
  - Uses `.section .text` and `.section .rdata`.
  - Adapts to Win64 calling convention explicitly: e.g. `hash_many` remaps `rcx/rdx/r8/r9` into Unix-like working registers, and later arguments/flags are read from stack slots such as `[rbp+0x68]`, `[rbp+0x70]`, etc.
  - Preserves Win64 nonvolatile vector registers `xmm6`-`xmm15`, plus callee-saved GPRs. This is the main structural difference from the Unix file.
- Important symbols:
  - `blake3_hash_many_avx512`: same algorithmic structure as the Unix version, including 16-lane ZMM fast path and 8/4/2/1-lane tails, but wrapped in Win64 register preservation and parameter shuffling.
  - `blake3_compress_in_place_avx512`: single-block compression; stores/restores `xmm6`-`xmm9`.
  - `blake3_compress_xof_avx512`: single-block XOF compression; writes four XMM chunks to the output pointer loaded from the stack.
  - Constants are identical in role to the Unix file: `INDEX0`, `INDEX1`, `ADD0`, `ADD1`, `ADD16`, `BLAKE3_BLOCK_LEN`, `BLAKE3_IV`.
- Dependencies and integration role:
  - Same AVX-512 instruction requirements as the Unix version.
  - This file is specifically the MinGW/GNU-assembler Windows implementation; its main integration job is ABI compatibility rather than algorithmic variation.
  - Visible routines cover hash-many and single-block compression/XOF, but this file does not show a `blake3_xof_many_avx512` implementation/export.
- Risks:
  - Stack-layout coupling is even more delicate than on Unix because Win64 shadow space, stack-passed args, and saved XMM spills all affect offsets.
  - Missing or mismatched preservation of Win64 nonvolatile XMM registers would corrupt caller state; this file handles that explicitly, so edits must preserve it.
  - Large copied round bodies mean bug fixes must usually be applied in multiple places.
  - As with the Unix file, safe use depends on external CPU-feature dispatch.
- Study notes:
  - Most algorithmic analysis can be shared with the Unix file; the main additional study topic here is Win64 ABI adaptation.
  - Compare the prologues/epilogues first, then compare one tail path and one 16-lane path against the Unix file to see that the math/shuffle core is effectively the same.
