# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse41_x86-64_unix.S

Source group: `group-006384-eaaacf607edc`
Grouped report: `Docs/researches/groups/group-006384-eaaacf607edc_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse41_x86-64_unix.S`
Purpose: Unix x86-64 assembly backend for the SSE4.1 implementation, exporting hidden/global symbols for `blake3_hash_many_sse41`, `blake3_compress_in_place_sse41`, and `blake3_compress_xof_sse41`. It targets SysV-style platforms, with Apple/ELF section handling and optional CET support.

Important symbols/configuration:
- CET/visibility glue: `_CET_ENDBR`, `HIDDEN`, `.note.GNU-stack`, Apple vs ELF section directives.
- `blake3_hash_many_sse41`: 4-way hash path with 2-way and 1-way tails.
- `blake3_compress_in_place_sse41`, `blake3_compress_xof_sse41`: single-block primitives.
- Tables: `BLAKE3_IV`, `ROT16`, `ROT8`, `ADD0`, `ADD1`, `BLAKE3_IV_*`, `BLAKE3_BLOCK_LEN`, `CMP_MSB_MASK`.

Dependencies:
- Includes `llvm_blake3_prefix.h`.
- Relies on SysV x86-64 calling convention: arguments arrive in registers, with later ones spilled at `[rbp+offset]`.
- Requires SSE4.1 features: `pshufb`, `pinsrd`, `pblendw`, `blendvps`.

Integration role:
- Unix assembly acceleration counterpart to the SSE4.1 C implementation.
- `hash_many` closely mirrors `blake3_hash4_sse41` plus inline tail handling, but in fully unrolled assembly.
- Uses `ROT16`/`ROT8` tables with `pshufb`, making rotations cheaper and closer to the intrinsic C backend than the SSE2 assembly is.

Risks:
- The Unix ABI path differs materially from Windows; argument packing and preserved-register expectations are platform-sensitive.
- The tail handling mixes `pinsrd`, `pblendw`, and `blendvps`; small lane-order mistakes would be hard to detect by inspection.
- Visibility/CET/macOS conditional assembly adds build-system sensitivity beyond pure algorithmic correctness.

Study notes:
- Compared with the SSE2 assembly, this file is much closer to the SSE4.1 C logic because it can use `pshufb` and `pblendw` directly.
- `ROT16` and `ROT8` are the byte-permutation masks corresponding to `rot16` and `rot8` in the C file.
- The 4-way path maintains low/high counter vectors in stack slots `[rsp+0x110]` and `[rsp+0x120]`, analogous to `load_counters` in the C backend.
