# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_lastprivate_codegen.cpp

Source group: `group-005967-1ce07601b355`
Grouped report: `Docs/researches/groups/group-005967-1ce07601b355_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_lastprivate_codegen.cpp`

- Purpose: codegen regression test for `#pragma omp target teams distribute simd lastprivate(...)`, checking both host fallback and target-offload lowering rather than semantics diagnostics (`expected-no-diagnostics`).
- Configuration matrix: exercises `-fopenmp` and `-fopenmp-simd`, two target triples (`powerpc64le-*`, `i386-*`), and PCH reuse. `CHECK1/3/5/7/9/11/13/15` split expectations by target width, offload mode, and `LAMBDA` vs non-`LAMBDA` source path.
- Important source symbols:
  - `template <class T> struct S` with ctor/dtor/conversion operator gives a non-trivial type for copy/construct/destroy checks.
  - `template <typename T> T tmain()` tests templated lowering of `lastprivate` on scalar, array, object array, and reference entries.
  - `main()` has two variants: `LAMBDA` path stresses captured globals/refs/volatile access; non-`LAMBDA` path stresses explicit mapping/offload runtime setup.
- Important codegen expectations:
  - Offload entry functions `__omp_offloading_*` and outlined team functions are emitted and invoked via `__tgt_target_kernel` or host fallback calls.
  - Team-distribute scheduling uses `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, and `__kmpc_for_static_fini`.
  - `lastprivate` copies back the final iteration state for scalars, arrays, object arrays, and references; non-trivial objects use ctor/dtor plus `llvm.memcpy`-based element copy loops.
  - Pointer-size/ABI differences are explicit: ppc64le checks use 64-bit pointer-cast paths and align 8; i386 checks use 32-bit pointer/value passing and different `memcpy` intrinsics.
- Dependencies/integration role: tied to Clang OpenMP lowering, LLVM IR shape, libomp/libomptarget runtime entrypoints, and ABI-sensitive argument packing in `__tgt_kernel_arguments`.
- Risks:
  - Highly brittle against benign IR changes because checks pin allocas, alignment, outlined function signatures, and copy-loop structure.
  - Duplicated clause entries (`s_arr, s_arr`, `var, var`) make this a useful corner-case test, but also increase maintenance noise.
  - Auto-generated assertions reduce manual drift but still require regeneration when lowering changes intentionally.
- Study notes: compare `CHECK9/11` against `CHECK13/15` to separate full target-offload lowering from `-fopenmp-simd` local lowering; compare `CHECK1/3` against `CHECK9/11` to isolate lambda-capture handling versus explicit map/offload setup.
