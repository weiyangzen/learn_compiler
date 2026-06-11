# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse2_x86-64_unix.S

Source group: `group-006383-559bf379b1db`
Grouped report: `Docs/researches/groups/group-006383-559bf379b1db_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse2_x86-64_unix.S`
- Purpose: Hand-written Unix x86-64 SSE2 assembly implementations of `blake3_hash_many_sse2`, `blake3_compress_in_place_sse2`, and `blake3_compress_xof_sse2`, with both prefixed and underscore-prefixed exported names.
- Important symbols/configuration: Uses `.intel_syntax`, ELF/Mach-O visibility handling, optional CET end-branch markers, and rodata constants for IVs, counter increments, blend masks, and block length. The code implements 4-way hashing with 2-way and 1-way tail paths.
- Dependencies: Bound to the prototypes in `blake3_impl.h` and selected from dispatch on x86/SSE2-capable Unix-like targets. It depends on SysV x86-64 calling convention and assembler preprocessing via `llvm_blake3_prefix.h`.
- Integration role: This is an optimized assembly substitute for the SSE2 intrinsic C backend on supported Unix x86-64 platforms, covering both batched and single-block public APIs.
- Risks: The file is very fragile: deep manual unrolling, explicit stack frame slot use, macro/visibility differences across ELF vs Apple, and multiple tail handlers in one routine. Constant-table masks like `PBLENDW_*` emulate operations unavailable in SSE2, so seemingly minor data-layout edits can break message scheduling.
- Study notes: The 4-lane `hash_many` path maps closely to the logic in `blake3_sse2.c`, but with all shuffles/unpacks flattened into assembly. The tail sections are worth reading separately: first 2-input fallback, then 1-input fallback, then standalone compression/XOF entry points, all sharing the same core round structure.
