# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx512_x86-64_windows_msvc.asm

Source group: `group-006383-559bf379b1db`
Grouped report: `Docs/researches/groups/group-006383-559bf379b1db_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx512_x86-64_windows_msvc.asm`
- Purpose: Windows/MSVC x86-64 hand-written AVX-512 implementation of BLAKE3 entry points `blake3_hash_many_avx512`, `blake3_compress_in_place_avx512`, and `blake3_compress_xof_avx512`, plus underscore-prefixed aliases for MSVC/C ABI compatibility.
- Important symbols/configuration: `_TEXT` exports three routines; `_RDATA` defines permutation/control tables `INDEX0`, `INDEX1`, counter increments `ADD0`, `ADD1`, `ADD16`, fixed `BLAKE3_BLOCK_LEN`, and IV words. `k1` is used as a per-lane activity mask for `increment_counter`; `k2`/`k3` handle carry/merge logic.
- Dependencies: Assumes Windows x64 calling convention and AVX-512F/VL/DQ-style instruction availability. It is tied to prototypes in `blake3_impl.h` and selected from `blake3_dispatch.c`. The code depends on exact stack argument offsets for later parameters.
- Integration role: This is the highest-throughput x86 backend for `hash_many`, processing 16 inputs at once when possible, then falling back internally to 8/4/2/1-lane tails. The two scalar-ish compression routines provide single-block APIs used by dispatch for non-batched compression/XOF on Windows.
- Risks: Extremely ABI-sensitive and hard to audit. The comments note `ml64.exe` syntax gaps, so some broadcast/add forms are encoded via workarounds. Correctness depends on preserved register handling, mask semantics, stack alignment, and exact tail-lane state updates; these are all regression-prone during edits. `blake3_xof_many_avx512` is notably absent here, matching the Windows dispatch exclusion.
- Study notes: The file is easiest to read in layers: prologue/ABI save-restore, counter vector setup, 16-lane outer loop, then progressively smaller tail handlers. The long AVX-512 round body is an unrolled BLAKE3 compression schedule over transposed message vectors, followed by a transpose-back/writeout stage. Compare its round structure with the portable/SSE2 code to map the arithmetic back to BLAKE3’s G function and 7-round schedule.
