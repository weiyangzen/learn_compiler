# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512cd-builtins.c

Source group: `group-005726-936a38807acf`
Grouped report: `Docs/researches/groups/group-005726-936a38807acf_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512cd-builtins.c`
- Purpose: CodeGen regression test for AVX-512CD intrinsics, checking both emitted LLVM IR and `constexpr` evaluation paths in C/C++ and under the experimental constant interpreter.
- Configuration: `RUN:` lines cover `x86_64` and `i386`, C and C++, `-ffreestanding`, `-flax-vector-conversions=none`, `-Wall -Werror`, and `+avx512cd`. `UNSUPPORTED: target=arm{{.*}}` documents an arm-side crash, with a linked LLVM issue.
- Important symbols: wrappers for `_mm512_conflict_epi64/epi32`, masked and maskz variants, `_mm512_lzcnt_epi32/epi64`, `_mm512_broadcastmb_epi64`, and `_mm512_broadcastmw_epi32`. `TEST_CONSTEXPR(...)` plus `match_v8di` / `match_v16si` validate functional semantics at compile time.
- Dependencies: `<immintrin.h>` supplies the intrinsic interfaces; `"builtin_test_helpers.h"` supplies the constexpr/assertion helpers used throughout.
- Integration role: verifies Clang lowers conflict-detection builtins to `@llvm.x86.avx512.conflict.{q,d}.512`, lowers lzcnt via generic `llvm.ctlz` plus explicit zero-handling selects, and expands broadcast-from-mask intrinsics into scalar mask extension plus vector assembly operations.
- Risks: FileCheck patterns are intentionally structural and can break on harmless IR reshaping; the lzcnt checks are sensitive to zero-input semantics; constexpr coverage makes this file guard both frontend constant folding and backend lowering, so failures can come from either layer.
- Study notes: the most instructive parts are the contrast between direct intrinsics vs masked/maskz forms, and the explicit `ctlz(..., true)` plus zero-fixup sequence, which shows Clang preserving architectural lzcnt behavior rather than relying on raw LLVM undefined-zero semantics.
