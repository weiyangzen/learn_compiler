# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_num_threads_codegen.cpp

Source group: `group-006004-43f26da5ae94`
Grouped report: `Docs/researches/groups/group-006004-43f26da5ae94_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_num_threads_codegen.cpp`

- Purpose: LLVM IR regression test for `#pragma omp teams distribute parallel for simd num_threads(...)` under offloading. It checks both host-side launch lowering and outlined device/kernel code for constant, template, and user-defined-type `num_threads` expressions.
- Important symbols/configuration: `foo()`, `struct S` (`S(intptr_t)`, `operator char()`, destructor), and `template <typename T, int C> int tmain()`. The `RUN:` lines exercise `-fopenmp` vs `-fopenmp-simd`, OpenMP 4.5 vs default version, and PCH/non-PCH paths, all targeting `powerpc64le-ibm-linux-gnu`. `CHECK1`/`CHECK5` validate full OpenMP offload IR; `CHECK3` validates the `-fopenmp-simd` path.
- Dependencies and ABI surface: Clang test harness `%clang_cc1`, `FileCheck`, OpenMP runtime entry points such as `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_push_num_threads`, plus C++ EH/runtime pieces like `__gxx_personality_v0` and `__clang_call_terminate`.
- Integration role: This is a codegen contract test for Clang’s OpenMP lowering. It verifies that `num_threads(2)`, `num_threads(C)`, `num_threads(T(23))`, and `num_threads(a)` are propagated into kernel launch metadata and into outlined runtime calls, including fallback host execution when `__tgt_target_kernel` fails.
- Risks: The test is intentionally brittle. It depends on exact IR structure, outlined function naming/line anchors (`l50`, `l55`, etc.), runtime call order, and target ABI details. Small lowering refactors can break checks without changing frontend semantics.
- Study notes: The most useful contrast is `CHECK1/CHECK5` vs `CHECK3`: full OpenMP emits target/offload runtime plumbing, while `-fopenmp-simd` stays as local loop code with no offload runtime calls. Also note how class-based `num_threads(T(23))` becomes ctor + conversion logic for `S`, and how dynamic `char` values are captured as `i8` then widened before `__kmpc_push_num_threads` / `__tgt_target_kernel`.
