# Research: sources/llvm-project/clang/lib/Headers/xopintrin.h

Source group: `group-004943-7bb71ce40fe0`
Grouped report: `Docs/researches/groups/group-004943-7bb71ce40fe0_research.md`

## `sources/llvm-project/clang/lib/Headers/xopintrin.h`
- Purpose: exposes AMD XOP intrinsics through inline wrappers and macros, only when included via `<x86intrin.h>`.
- Important symbols/configuration: inclusion guard enforces indirect inclusion; `__DEFAULT_FN_ATTRS` and `__DEFAULT_FN_ATTRS256` target `"xop"` with min vector width 128/256; constexpr variants enabled for C++11+.
- Visible API groups: multiply-accumulate families (`_mm_macc*`, `_mm_madd*`), horizontal add/subtract families, conditional move (`_mm_cmov_si128`, `_mm256_cmov_si256`), byte permute, rotate/shift/arithmetic shift families, packed compare families via `_mm_com_*` plus `_MM_PCOMCTRL_*`, `vpermil2*` permutes, fractional extract (`_mm_frcz_*`, `_mm256_frcz_*`).
- Dependencies: `fma4intrin.h` and many XOP builtins like `__builtin_ia32_vpmac*`, `vpcom*`, `vpermil2*`, `vfrcz*`; uses vector typedefs from previously included x86 intrinsic headers.
- Integration role: thin frontend compatibility layer mapping Intel-style intrinsic spellings to XOP codegen builtins; keeps older AMD ISA support usable from portable C/C++ source.
- Risks: XOP is niche and effectively legacy; many macros require immediate constants and will fail or pessimize if misused; target attribute means accidental use on unsupported CPUs is a compile/runtime portability hazard.
- Study notes: the compare helper explosion is mostly wrappers over a small set of `_mm_com_{e,}pu*`/`_mm_com_epi*` macros; conditional moves are implemented as pure bitwise selects, not dedicated builtins.
