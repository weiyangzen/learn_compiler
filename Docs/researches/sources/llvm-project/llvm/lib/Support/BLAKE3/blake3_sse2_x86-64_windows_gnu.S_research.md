# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse2_x86-64_windows_gnu.S

Source group: `group-006384-eaaacf607edc`
Grouped report: `Docs/researches/groups/group-006384-eaaacf607edc_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse2_x86-64_windows_gnu.S`
Purpose: GNU-style x86-64 Windows assembly backend for BLAKE3 SSE2, exporting `blake3_hash_many_sse2`, `blake3_compress_in_place_sse2`, and `blake3_compress_xof_sse2` with both plain and leading-underscore names. It implements the Windows ABI directly, including saving nonvolatile GPRs and XMM6-XMM15.

Important symbols/configuration:
- `blake3_hash_many_sse2`: main 4-way parallel hash path plus 2-way and 1-way tail handlers.
- `blake3_compress_in_place_sse2`: single-block CV update.
- `blake3_compress_xof_sse2`: single-block XOF output path writing 64 output bytes.
- Read-only tables: `BLAKE3_IV*`, `BLAKE3_BLOCK_LEN`, `ADD0`, `ADD1`, `CMP_MSB_MASK`, and `PBLENDW_*` masks used to emulate SSE4.1-style lane blending with SSE2 instructions.

Dependencies:
- Includes `llvm_blake3_prefix.h`, presumably for symbol prefixing/namespace control.
- Depends on Windows x64 register/stack argument layout; stack slots like `[rbp+0x68]`, `[rbp+0x70]`, etc. are ABI-sensitive.
- Depends on SSE2 integer/vector ops only; no SSE4.1 instructions appear.

Integration role:
- High-performance Windows/GNU codegen target for BLAKE3 when SSE2 is available.
- `hash_many` processes four inputs in parallel, transposes message lanes into SIMD form, runs seven unrolled rounds, then de-transposes output.
- Tail code handles remaining 2 or 1 inputs without calling out to C.

Risks:
- Extremely duplicated, fully unrolled code is hard to audit and keep in sync with higher-level implementations.
- Counter increment/carry handling (`ADD0/ADD1` plus `CMP_MSB_MASK`) is subtle and easy to break.
- Tail paths use different packing logic from the 4-way path; regressions can hide there.
- Manual preservation/restoration of Windows nonvolatile XMM registers is correctness-critical.

Study notes:
- The assembly maps directly onto BLAKE3’s 7-round compression structure: add/xor/rotate steps appear as `paddd`, `pxor`, and shift/or sequences for rotates.
- The 4-way path stores transposed message words on the stack at `[rsp+0x00..0xF0]`.
- SSE2 lacks `pshufb`/`pblendw`, so byte rotations are synthesized with shuffle/shift logic and blend masks.
