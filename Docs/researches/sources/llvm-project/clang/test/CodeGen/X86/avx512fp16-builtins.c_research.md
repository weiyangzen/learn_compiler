# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-builtins.c

Source group: `group-005727-0cc24dde53e9`
Grouped report: `Docs/researches/groups/group-005727-0cc24dde53e9_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-builtins.c`
Purpose: the main AVX512-FP16 builtin lowering regression suite, spanning constexpr folding, generic IR formation, target intrinsic selection, masking behavior, conversions, loads/stores, comparisons, reductions, and complex-half operations.

Important symbols/configuration:
- `RUN` lines cover C/C++, x86_64 and i686, plus `-fexperimental-new-constant-interpreter`.
- Uses `<immintrin.h>` and `builtin_test_helpers.h`.
- `TEST_CONSTEXPR(...)` checks constant folding for many constructors, casts, arithmetic cases, and special values.
- Function groups visibly cover:
  - constructors/casts/zero/undefined helpers,
  - scalar `_sh` lane-0 ops,
  - vector arithmetic/min/max/abs/conj,
  - compare-mask builtins,
  - load/store/move helpers,
  - reciprocal/sqrt/getexp/getmant/scalef/reduce/roundscale,
  - huge conversion surface between half/float/double/int/uint widths,
  - fused multiply-add/sub variants,
  - complex scalar and packed-half complex intrinsics,
  - reductions and permutation/blend helpers,
  - alias intrinsics that should lower identically to primary names.

Dependencies:
- AVX512-FP16 target support in Clang/LLVM.
- LLVM generic ops (`fadd`, `sitofp`, `fcmp`, `llvm.fma.*`, reductions, shuffles, masked load/store).
- Many x86 target intrinsics such as `llvm.x86.avx512fp16.*`, plus AVX512 conversion helpers.

Integration role:
- This is effectively the frontend contract for AVX512-FP16 builtin lowering.
- It validates which builtins become plain LLVM IR, which require x86-specific intrinsics, how masks are represented, and which operations are constexpr-foldable.

Risks:
- Extremely large and monolithic; failures can be hard to isolate and updates can be noisy.
- Many checks depend on exact IR spelling (`bitcast`, `freeze`, `select`, specific intrinsic names), so harmless IR canonicalization can break the file.
- Copy/paste surface is large, especially in the repeated mask/round/maskz/mask3 families.

Study notes:
- Broad lowering pattern:
  - simple vector math often becomes generic LLVM IR (`fadd`, `fsub`, `fmul`, `fdiv`, `fcmp`);
  - explicit rounding, transcendental helpers, many conversions, and FP16-specific ops become `llvm.x86.avx512fp16.*`;
  - scalar `_sh` intrinsics usually `extractelement` lane 0, operate on `half`, then `insertelement` back;
  - mask forms commonly `bitcast` scalar mask integers to `<N x i1>` and use `select`;
  - packed complex-half helpers often bitcast through `<4 x float>` or `<16 x float>` and call dedicated complex intrinsics.
- The constexpr checks are as important as the IR checks: they assert frontend semantic folding, not just backend lowering.
- `__x86_64__` guards isolate 64-bit scalar conversion coverage from 32-bit builds.
