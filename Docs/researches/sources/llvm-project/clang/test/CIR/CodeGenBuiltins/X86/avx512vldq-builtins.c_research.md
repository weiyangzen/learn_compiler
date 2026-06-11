# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vldq-builtins.c

Source group: `group-005066-cc595568ff22`
Grouped report: `Docs/researches/groups/group-005066-cc595568ff22_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vldq-builtins.c`
Purpose: tests AVX512VL+DQ mask/vector conversions for 32-bit and 64-bit lanes, plus VL-sized `fpclass` mask operations and a few insert helpers.

Important symbols/configuration: target features are `+avx512dq +avx512vl`; OGCG runs on Darwin. Important symbols are `_mm{,256,512}_movm_epi{32,64}`, `_mm{,256}_movepi{32,64}_mask`, insert shuffles, and `llvm.x86.avx512.fpclass.{pd,ps}.{128,256}`.

Dependencies/integration role: depends on `<immintrin.h>` and CIR vector shuffles to adapt small scalar masks to 2-/4-lane vectors or to repack 2-/4-lane predicate results back into `__mmask8`. It fills the width gap between full-width `avx512dq` and BW/VL mask coverage.

Risks: some fpclass tests require two-step repacking through zero-extended shuffled `<8 x i1>` masks, which is subtle and brittle; these are especially sensitive to frontend choices about how `__mmask8` is represented for 2- and 4-lane predicates.

Study notes: this file makes the mask ABI mismatch explicit: 128/256-bit `pd/ps` predicates naturally produce 2 or 4 lanes, but the user-visible type is still `__mmask8`, so CIR must shuffle predicate bits into an 8-bit container before the final bitcast.
