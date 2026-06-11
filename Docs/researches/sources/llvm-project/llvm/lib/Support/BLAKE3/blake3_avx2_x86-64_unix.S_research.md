# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx2_x86-64_unix.S

Source group: `group-006380-356297037217`
Grouped report: `Docs/researches/groups/group-006380-356297037217_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx2_x86-64_unix.S`
- Purpose: hand-written x86-64 Unix assembly implementation of the AVX2 BLAKE3 `hash_many` backend.
- Important symbols/configuration: exports both `_blake3_hash_many_avx2` and `blake3_hash_many_avx2`; uses `llvm_blake3_prefix.h`, CET support hooks, hidden visibility, Intel syntax, and large `.rodata` constant tables (`ADD0`, `ADD1`, `BLAKE3_IV_*`, `ROT16`, `ROT8`, `CMP_MSB_MASK`). The routine contains specialized paths for batches of 8, 4, 2, and 1 inputs.
- Dependencies/configuration: compiled only for `__x86_64__`; intended to be selected by the BLAKE3 CMake logic on supported Unix-like x86-64 targets.
- Integration role: fastest visible backend for the AVX2 path, replacing the C intrinsic kernel when assembly is allowed.
- Risks: extremely high maintenance cost and platform sensitivity. It relies on ABI details, stack alignment, vector register usage, and exact parity with the portable/C intrinsic implementations. Any algorithm change in the higher-level BLAKE3 code must be mirrored here carefully.
- Study notes: treat this as an optimized translation of the AVX2 C backend. The easiest way to study it is by matching the 8-way main loop and the 4/2/1 tail paths to `blake3_hash_many_avx2` and `blake3_hash8_avx2` in the C source.
