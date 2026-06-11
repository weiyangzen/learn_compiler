# Research: sources/llvm-project/clang/lib/Headers/adcintrin.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/adcintrin.h`
- Purpose: exposes x86 carry-chain add/subtract intrinsics corresponding to `ADC` and `SBB`.
- Important symbols/config: `_addcarry_u32`, `_subborrow_u32`, plus `_addcarry_u64` and `_subborrow_u64` on `__x86_64__`; uses `__DEFAULT_FN_ATTRS` and `__INLINE` to get constexpr-capable C++ inline wrappers.
- Dependencies/integration: restricted to x86/x86_64; implemented via `__builtin_ia32_addcarryx_u32/u64` and `__builtin_ia32_subborrow_u32/u64`.
- Risks/study notes: pointer output parameter holds the arithmetic result while return value is carry/borrow; despite the header name, 32-bit add uses the `addcarryx` builtin, so backend lowering, not header spelling, determines the exact emitted instruction form.
