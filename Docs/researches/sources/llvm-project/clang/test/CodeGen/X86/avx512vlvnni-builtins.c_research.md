# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vlvnni-builtins.c

Source group: `group-005732-0f2d815daa38`
Grouped report: `Docs/researches/groups/group-005732-0f2d815daa38_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlvnni-builtins.c`
Purpose: verifies AVX512VNNI dot-product intrinsics when used through AVX512VL 128/256-bit forms.  
Key symbols/config: wrappers for `_mm{,256}_{mask,maskz,}dpbusd/dpbusds/dpwssd/dpwssds_epi32`; `RUN:` lines cover C/C++ and i386/x86_64 Darwin with `+avx512vnni +avx512vl`.  
Dependencies/integration: uses `<immintrin.h>` only; checks lowering to `llvm.x86.avx512.vpdpbusd.*`, `vpdpbusds.*`, `vpdpwssd.*`, `vpdpwssds.*` plus mask `select`s.  
Risks/study notes: no `constexpr` coverage here, only IR mapping; useful contrast with plain AVXVNNI tests because these paths require AVX512 mask semantics even at 128/256 widths.
