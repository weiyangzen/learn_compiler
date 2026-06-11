# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_impl.h

Source group: `group-006383-559bf379b1db`
Grouped report: `Docs/researches/groups/group-006383-559bf379b1db_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_impl.h`
- Purpose: Shared internal header defining platform macros, constants, helper routines, flags, and cross-backend function declarations for LLVM’s embedded BLAKE3 implementation.
- Important symbols/configuration: Internal flag bits `CHUNK_START`, `CHUNK_END`, `PARENT`, `ROOT`, `KEYED_HASH`, `DERIVE_KEY_CONTEXT`, `DERIVE_KEY_MATERIAL`; architecture macros `IS_X86`, `IS_X86_64`, `IS_X86_32`, `IS_AARCH64`; `BLAKE3_USE_NEON` autodetection; `MAX_SIMD_DEGREE`; constants `IV[8]` and `MSG_SCHEDULE[7][16]`. Inline helpers cover bit ops, endian-safe `load32`/`store32`, counter splitting, and CV/key/block word loads.
- Dependencies: Pulls public constants/types from `llvm-c/blake3.h`, LLVM visibility annotations from `llvm/Support/Compiler.h`, and symbol-prefix control from `llvm_blake3_prefix.h`.
- Integration role: This is the common ABI and constant source for every backend. Dispatch, portable C, NEON, SSE2, and AVX-512 implementations all rely on the same IV, message schedule, block length constants, and exported prototype set.
- Risks: Small helper changes have repo-wide impact. The platform macro logic controls which backends even compile, and mismatches between declarations here and assembly/C implementations would surface as link or ABI bugs. `BLAKE3_USE_NEON` defaults to enabled on little-endian AArch64, so cross-compilation behavior depends heavily on preprocessor environment.
- Study notes: This file gives the canonical algorithm vocabulary. If studying other files, use this as the reference for meaning of counters, flags, output sizes, and per-backend entry points.
