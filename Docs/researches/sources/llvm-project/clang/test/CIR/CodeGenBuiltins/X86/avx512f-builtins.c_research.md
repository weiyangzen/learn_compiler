# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512f-builtins.c

Source group: `group-005066-cc595568ff22`
Grouped report: `Docs/researches/groups/group-005066-cc595568ff22_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512f-builtins.c`
Purpose: large AVX512F baseline suite covering undefined-value intrinsics, shuffles/inserts/extracts, gathers/scatters, mask boolean helpers, rotate-right via funnel shifts, pack/narrow conversions, and arithmetic builtins like `mul_epi32/mul_epu32`.

Important symbols/configuration: `RUN` lines span C/C++, CIR and LLVM emission, plus Apple Darwin and MSVC legacy codegen; `+avx512f` is the central feature. Common checked forms are `cir.vec.shuffle`, `cir.vec.masked_load/store`-adjacent intrinsics, `cir.call_llvm_intrinsic "fshr"`, `masked gather/scatter` intrinsic names, and explicit compare/bitcast mask materialization.

Dependencies/integration role: depends on `<immintrin.h>` and many LLVM intrinsics, especially `llvm.x86.avx512.mask.gather.*`, `llvm.x86.avx512.mask.scatter.*`, vector funnel shifts, and vector reductions/selects induced by frontend headers. This is effectively the “core AVX512 CIR lowering matrix” for full-width vectors and mask16/mask8 behavior.

Risks: several `CIR:` comments for gather intrinsics visibly omit a closing quote in the comment text, which is a maintenance hazard for FileCheck readability and possibly matching; gather/scatter tests only verify intrinsic presence, not full operand structure; many extract/mask tests depend on precise shuffles and explicit zero/poison conventions.

Study notes: strongest file for learning CIR idioms. Repeated patterns include “scalar mask -> `<N x i1>` -> select/and/or -> repack”, “rotate right == `llvm.fshr` with splat immediate”, and “masked extract/convert == shuffle/trunc + `cir.vec.ternary`”. The undefined intrinsics are treated as zero-initialized in these expectations, not poison.
