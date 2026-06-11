# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_firstprivate_codegen.cpp

Source group: `group-005946-ebd774b2ad23`
Grouped report: `Docs/researches/groups/group-005946-ebd774b2ad23_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_firstprivate_codegen.cpp`
- Purpose: IR/codegen regression test for `#pragma omp target teams distribute firstprivate(...)` in C++ for both normal host fallback and offload entry generation. It validates object copying, scalar casting, array handling, lambda capture behavior, and architecture-specific ABI differences.
- Configuration: `RUN:` lines cover PowerPC64LE and i386 targets, both direct compile and PCH replay, plus `-fopenmp-simd` negative checks to ensure no OpenMP runtime/offload calls are emitted in SIMD-only mode. `LAMBDA` switches the source into a lambda-capture variant checked with `CHECK9`.
- Important symbols:
  - `struct St`: helper type with nontrivial copy constructor used to force constructor-based firstprivate copying.
  - `template <class T> struct S`: main nontrivial payload type; constructors read `volatile int g`, and copy construction takes an optional `St`, making copying visible in IR.
  - `tmain<T>()`: templated target-teams-distribute case over local scalar `t_var`, POD array `vec`, nontrivial array `s_arr`, and reference `var`.
  - `main()`: global-variable case and, under `LAMBDA`, firstprivate capture of `g`, `g1`, and static local `sivar`.
  - `CHECK1`, `CHECK3`, `CHECK9`: FileCheck prefixes for 64-bit PPC, 32-bit i386, and lambda mode.
- Dependencies visible in checks:
  - OpenMP device/runtime entry points: `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`.
  - C++ lifetime/runtime pieces: `__cxa_atexit`, synthesized constructors/destructors, `llvm.memcpy`.
  - Offload metadata objects: `.offload_sizes`, `.offload_maptypes`, region IDs, `__omp_offloading_*` entry names.
- Integration role: exercises Clang’s lowering pipeline from pragma parsing through outlined function generation, argument marshalling into `__tgt_kernel_arguments`, firstprivate materialization on the device side, and host fallback emission when offload launch fails.
- Risks/regressions this guards:
  - Wrong ABI width/signature differences between 64-bit and 32-bit targets.
  - Treating nontrivial firstprivate objects as raw memcpy instead of constructor-based copies.
  - Mishandling references and volatile globals in lambda capture lowering.
  - Missing destructor cleanup for firstprivate arrays/temporaries in outlined regions.
  - Accidental OpenMP runtime emission under `-fopenmp-simd`.
- Study notes:
  - The checks make the firstprivate strategy explicit: POD arrays use `llvm.memcpy`, while `S<T>` arrays are elementwise copy-constructed with temporary `St`.
  - Scalar firstprivate values are widened/casted into ABI-sized temporaries before being passed into outlined/offload functions.
  - The lambda variant is useful for understanding how Clang lowers captured globals/references versus ordinary local firstprivate variables.
