# Research: sources/llvm-project/clang/lib/Headers/arm_acle.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/arm_acle.h`
- Purpose: large Arm C Language Extensions surface for non-NEON intrinsics: barriers, hints, swap, prefetch, bit ops, DSP/SIMD32 helpers, CRC, special registers, MTE, coprocessor access, RNG, GCS, and more.
- Symbols/configuration: requires `__ARM_ACLE`; heavily feature-gated on `__ARM_32BIT_STATE`, `__ARM_64BIT_STATE`, `__ARM_FEATURE_*`, architecture levels, and per-function `target(...)` attributes like `"crc"`, `"v8.3a"`, `"v8.5a"`, `"ls64"`, `"rand"`, `"gcs"`.
- Dependencies/integration: built almost entirely from Clang builtins plus a few inline algorithms (`__ror*`, `__rev16*`) and one inline-asm fallback in `__swp`; it is the broad umbrella header for scalar Arm ACLE compatibility.
- Risks/study notes: semantics vary substantially by feature macro and target state; `__swp` is especially worth reading because it conditionally chooses atomic builtin/libcall/inline-asm paths, making codegen behavior architecture- and OS-dependent.
