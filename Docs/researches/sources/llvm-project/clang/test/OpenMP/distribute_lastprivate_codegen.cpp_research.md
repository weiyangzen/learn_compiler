# Research: sources/llvm-project/clang/test/OpenMP/distribute_lastprivate_codegen.cpp

Source group: `group-005852-b0cd003df186`
Grouped report: `Docs/researches/groups/group-005852-b0cd003df186_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_lastprivate_codegen.cpp`

- Purpose: LLVM/Clang OpenMP codegen regression test for `#pragma omp distribute lastprivate(...)`, covering host fallback and target offload lowering, both in a lambda-based path (`LAMBDA`) and a template/class path (`tmain`, `S<T>`).
- Important symbols: `template<class T> struct S` is the non-trivial mapped type used to force constructor/destructor/copy codegen; `tmain<T>()` exercises `lastprivate` on scalars, arrays, class arrays, and references; `main()` has two variants, one stressing volatile/reference/static variables in a lambda and one stressing mapped aggregates plus static `svar`.
- Configuration matrix: `RUN:` lines cover `-fopenmp` and `-fopenmp-simd`, two targets (`powerpc64le` and `i386`), PCH/non-PCH flows, and generated IR checked under `CHECK1/3/9/11`. `-fopenmp-simd` asserts absence of OpenMP runtime/offload entry points via `--implicit-check-not="{{__kmpc|__tgt}}"`.
- Dependencies visible in IR: OpenMP host runtime calls `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`; target runtime call `__tgt_target_kernel`; LLVM intrinsics `llvm.memcpy`; generated offload entry functions and outlined team functions; class ctor/dtor symbols for `S<float>` and `S<int>`.
- Integration role: This file ties Clang front-end lowering to both OpenMP host runtime ABI and target offload ABI. It verifies how `lastprivate` propagates final iteration values back through scalar temporaries, arrays, references, static storage, and class objects, including target argument packing (`.offload_sizes`, `.offload_maptypes`, `__tgt_kernel_arguments`).
- Notable behaviors under test: 64-bit vs 32-bit ABI differences in pointer/value passing; fallback from `__tgt_target_kernel` failure to host stub; object lifetime around privatized arrays (`arrayctor`/`arraydestroy` patterns); duplicate `lastprivate` operands (`s_arr`, `var`) and reference/volatile handling (`g`, `g1`).
- Risks/regression points: lastprivate on references and aggregates is easy to mislower; duplicate clause entries can expose aliasing bugs; ABI width differences change whether scalars are widened/casted (`i64` on PPC64LE vs `i32` on i386); object copy/destruction sequencing in privatized arrays is sensitive to front-end lowering changes.
- Study notes: Read this as four IR families: lambda offload (`CHECK1/3`), non-lambda offload (`CHECK9/11`), host fallback blocks, and type-specific ctor/dtor emission. The most valuable checkpoints are the final `.omp.lastprivate.then` blocks, where copied-back values prove the lowering is correct.
