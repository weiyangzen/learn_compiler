# Research: sources/llvm-project/clang/lib/Headers/pkuintrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/pkuintrin.h`
Purpose: exposes Intel Protection Keys for Userspace intrinsics through Clang builtins. Core API is `_rdpkru_u32()` and `_wrpkru(unsigned int)`, both forced to target `"pku"` via `__DEFAULT_FN_ATTRS`. Dependencies are only `<immintrin.h>` inclusion discipline and the builtins `__builtin_ia32_rdpkru` / `__builtin_ia32_wrpkru`. Integration role is thin: a direct ABI surface for codegen, with no emulation or validation. Risk/study note: semantics are privileged/architectural; this header intentionally does not guard misuse beyond target selection.
