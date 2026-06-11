# Research: sources/llvm-project/clang/lib/Headers/amxtf32intrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/amxtf32intrin.h`
- Purpose: AMX TF32 matrix-multiply-accumulate interface, using FP32 inputs with truncated mantissa behavior described by the instruction spec.
- Symbols/configuration: active on `__x86_64__`; `__DEFAULT_FN_ATTRS_TF32` targets `"amx-tf32"`; offers macro `_tile_mmultf32ps` plus typed `__tile_mmultf32ps`.
- Dependencies/integration: relies on `__tile1024i` and follows the same wrapper pattern as other AMX compute headers, deriving instruction dimensions from source tile metadata.
- Risks/study notes: the instruction semantics intentionally zero lower mantissa bits and silence sNaNs before multiply; users need to treat it as reduced-precision math, not generic FP32 GEMM.
