# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse41_x86-64_windows_gnu.S

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse41_x86-64_windows_gnu.S`
- Purpose: hand-written SSE4.1 Windows x86-64 implementation of BLAKE3 hot paths: `blake3_hash_many_sse41`, `blake3_compress_in_place_sse41`, and `blake3_compress_xof_sse41`.
- Important symbols/config: exports both plain and underscore-prefixed entry points for Windows toolchain compatibility; includes `llvm_blake3_prefix.h`, so symbol names are macro-renamed into LLVM-private names at preprocess time. Uses `.intel_syntax`, `.rdata` constants (`BLAKE3_IV*`, `ROT8`, `ROT16`, `ADD0/ADD1`, `CMP_MSB_MASK`).
- Dependencies: assumes Windows x64 ABI, including register argument layout and callee-saved `xmm6`-`xmm15`; depends on SSE4.1 instructions such as `pinsrd`, `pblendw`, `pshufb`.
- Integration role: this is the GNU-assembler variant of LLVM’s vendored BLAKE3 backend used when building `LLVMSupportBlake3` for MinGW/GNU-style Windows assemblers.
- Risks: very ABI-sensitive stack slot usage (`[rbp+...]` for extra args), large manually unrolled round code is hard to audit, and any symbol-prefix mismatch would break linkage silently. Tail handling has separate 4-way / 2-way / 1-way paths that are easy to regress.
- Study notes: `hash_many` processes 4 inputs in parallel, then falls back to 2 or 1 lanes; counter advancement is vectorized via `ADD0/ADD1` and `CMP_MSB_MASK`; `compress_xof` writes 64 output bytes by XORing final state with input chaining value.
