# Research: sources/llvm-project/clang/lib/Headers/fma4intrin.h

Source group: `group-004933-ee0294a61c73`
Grouped report: `Docs/researches/groups/group-004933-ee0294a61c73_research.md`

## `sources/llvm-project/clang/lib/Headers/fma4intrin.h`
- Purpose: exposes AMD-style FMA4 intrinsics for 128-bit and 256-bit vectors.
- Important symbols/configuration: direct inclusion is blocked unless `__X86INTRIN_H` is active; includes `pmmintrin.h`; attributes target `fma4` with separate 128/256 min vector widths and optional `constexpr`.
- Implementation pattern: most operations use `__builtin_elementwise_fma` with sign changes on operands to express `macc`, `msub`, `nmacc`, `nmsub`; alternating add/sub variants use explicit builtins such as `__builtin_ia32_vfmaddsubps`.
- Dependencies/integration role: bridges Clang builtins to an older x86 ISA extension that is separate from standard FMA3 (`fma`).
- Risks: scalar helpers like `_mm_macc_ss`, `_mm_msub_sd`, etc. build results with `_mm_set_ss` / `_mm_set_sd`, which zero upper lanes rather than preserving them; that is a visible semantic difference from many scalar SSE/FMA wrappers in other headers.
- Study notes: FMA4 uses a distinct target feature and API surface even though many functions are expressible through generic fused-multiply-add builtins.
