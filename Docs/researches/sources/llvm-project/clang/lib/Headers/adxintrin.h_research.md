# Research: sources/llvm-project/clang/lib/Headers/adxintrin.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/adxintrin.h`
- Purpose: exposes ADX add-with-carry intrinsics corresponding to `ADCX`.
- Important symbols/config: `_addcarryx_u32` and `_addcarryx_u64` under `__x86_64__`; `__DEFAULT_FN_ATTRS` forces `__target__("adx")`.
- Dependencies/integration: must be included via `<immintrin.h>`; wrappers call `__builtin_ia32_addcarryx_u32/u64`.
- Risks/study notes: only addition intrinsics are present in the visible file; target attribute gating is the critical integration detail because these wrappers can compile even when the TU’s global target lacks ADX, relying on per-function codegen support.
