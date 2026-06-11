# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx2_x86-64_windows_msvc.asm

Source group: `group-006381-8742bf309511`
Grouped report: `Docs/researches/groups/group-006381-8742bf309511_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx2_x86-64_windows_msvc.asm`
- Purpose: MASM/MSVC-syntax twin of the Windows AVX2 `hash_many` routine, exporting `llvm_blake3_hash_many_avx2` and `_llvm_blake3_hash_many_avx2`.
- Export/interface details: `public` directives expose both prefixed names. The body is organized with named labels like `outerloop8`, `innerloop8`, `final7blocks`, `innerloop4`, `innerloop2`, `innerloop1`, making the control flow clearer than the GNU version but functionally equivalent.
- ABI details: Same Windows x64 preservation rules as the GNU file: saves callee-saved GPRs plus XMM6-XMM15, aligns the stack, restores state, and executes `vzeroupper` on unwind.
- Important symbols/configuration: `_RDATA` contains the same constants as the GNU file: `ADD0`, `ADD1`, `BLAKE3_IV_0..3`, `BLAKE3_BLOCK_LEN`, `ROT16`, `ROT8`, `CMP_MSB_MASK`, and `BLAKE3_IV`. These constants drive counter lane creation, IV injection, byte-shuffle rotates, and finalization.
- Main implementation role: Processes inputs in groups of 8 with a wide AVX2 transpose/compress/store loop, then falls back to explicit 4-way, 2-way, and 1-way paths for leftovers. Counter increment behavior is vectorized, and per-block flags are updated so the last block of each input can receive end flags.
- Dependencies: Pure assembly, but clearly coupled to surrounding BLAKE3 definitions such as block length, IV layout, message schedule assumptions encoded into the unrolled rounds, and the higher-level LLVM dispatcher that selects this backend on Windows/MSVC builds.
- Risks: Duplication with the GNU assembly file means fixes must be mirrored carefully. Because the implementation is handwritten and heavily unrolled, even small edits can silently break message permutation, tail handling, or output transposition. The stack-argument offsets are fixed and must match the caller exactly.
- Study notes: Read this as the canonical Windows AVX2 backend logic expressed in MASM form. The named tail labels make it easier to map batching strategy: `>=16` is not handled here, only `8 + 4 + 2 + 1` decomposition inside a single call.
