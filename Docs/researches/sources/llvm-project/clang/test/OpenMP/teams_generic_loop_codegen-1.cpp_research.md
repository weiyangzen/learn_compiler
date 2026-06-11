# Research: sources/llvm-project/clang/test/OpenMP/teams_generic_loop_codegen-1.cpp

Source group: `group-006014-5742d250e6cc`
Grouped report: `Docs/researches/groups/group-006014-5742d250e6cc_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_generic_loop_codegen-1.cpp`
- Purpose: regression test for Clang host-side LLVM IR generation of `#pragma omp target` + `#pragma omp teams loop`, covering explicit `num_teams/thread_limit`, VLAs, member/template contexts, and template instantiation. It also checks PCH round-trip stability and that `-fopenmp-simd` does not emit OpenMP/offload runtime calls.
- Important symbols/configuration:
  - `CK1`..`CK4` gate four scenarios: `teams_argument_global`, `teams_local_arg`, `SS<T,X,Y>::foo`, and `tmain/main`.
  - `RUN:` lines exercise `powerpc64le` and `i386` host/target pairs, `-fopenmp` vs `-fopenmp-simd`, and `-emit-pch` / `-include-pch`.
  - `CHECK1/3/9/11/17/19/25/27` encode architecture-specific expectations, especially pointer width, alignment, and integer cast width (`i64` on PPC64LE vs `i32` on i386 for many captured values).
  - Checked runtime/tooling symbols include `__tgt_target_kernel`, `__kmpc_push_num_teams`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, `llvm.stacksave`, `llvm.stackrestore`, and the generated `__omp_offloading_*` outlined entry points.
  - `[[STRUCT___TGT_KERNEL_ARGUMENTS]]`, `@.offload_sizes*`, and `@.offload_maptypes*` are central ABI-shaped artifacts being validated.
- Dependencies: Clang `cc1`, FileCheck, OpenMP host/offload codegen, libomp/libomptarget ABI naming, LLVM IR intrinsics for VLA stack management.
- Integration role: validates the lowering boundary between Clang front-end OpenMP semantics and the offload/runtime ABI. The file checks both the remote launch path (`__tgt_target_kernel`) and the local fallback outlined function, plus teams-loop scheduling inside the outlined region.
- Risks:
  - Highly brittle to harmless codegen shifts because checks are line-ordered and assert concrete allocas, stores, and kernel argument packing.
  - Architecture width differences are a major source of churn; this file intentionally hard-codes many 32-bit vs 64-bit distinctions.
  - VLA mapping (`teams_local_arg`, `main`) is subtle: wrong size computation, stack save/restore placement, or capture order would break ABI expectations.
  - Template/member cases depend on exact mapping of `this` vs subobject pointers; changes in capture strategy could invalidate checks.
- Study notes:
  - `CK1` and `CK4` are the places to study `num_teams(te)` / `thread_limit(th)` lowering via `__kmpc_push_num_teams`.
  - `CK2` and `CK4/main` show VLA offload packing: element count, byte-size patching into `DOTOFFLOAD_SIZES`, and `llvm.stacksave/stackrestore`.
  - `CK3` shows that a member `teams loop` maps the base object and the array field separately, then forks teams with the captured object pointer.
  - Comparing `CHECK1` vs `CHECK3`, `CHECK9` vs `CHECK11`, and `CHECK25` vs `CHECK27` is the fastest way to see the ABI impact of 64-bit vs 32-bit codegen.
