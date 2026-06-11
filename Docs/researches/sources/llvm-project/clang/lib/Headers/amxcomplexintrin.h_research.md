# Research: sources/llvm-project/clang/lib/Headers/amxcomplexintrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/amxcomplexintrin.h`
- Purpose: exposes AMX complex FP16 matrix-multiply-accumulate operations for real and imaginary result components.
- Symbols/configuration: enabled only on `__x86_64__`; `__DEFAULT_FN_ATTRS_COMPLEX` targets `"amx-complex"`; public macros `_tile_cmmimfp16ps` and `_tile_cmmrlfp16ps` map directly to builtins.
- Dependencies/integration: typed wrappers use `__tile1024i *dst` plus source tiles and derive `(m,n,k)` from `src0.row`, `src1.col`, and `src0.col`; integrates with the structured tile API established in `amxintrin.h`.
- Risks/study notes: correctness depends on consistent tile shapes across `dst/src0/src1`; wrappers mutate `dst->tile` in place and assume the caller already configured tile metadata correctly.
