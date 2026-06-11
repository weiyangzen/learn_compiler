# Research: sources/llvm-project/clang/test/OpenMP/for_private_reduction_codegen.cpp

Source group: `group-005871-c70391b3544a`
Grouped report: `Docs/researches/groups/group-005871-c70391b3544a_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_private_reduction_codegen.cpp`
Purpose: IR/codegen regression test for OpenMP `for` reductions involving `private` semantics, including a user-declared class reduction and scalar reductions using `reduction(original(private), ...)`. It checks the exact LLVM IR lowering for OpenMP 6.0.

Important symbols/configuration:
- `// RUN:` uses `-emit-llvm`, `-fopenmp-version=60`, and `FileCheck`; `expected-no-diagnostics` makes this purely codegen-focused.
- `class Sum` plus `#pragma omp declare reduction(sum_reduction:Sum : omp_out += omp_in) initializer(omp_priv = Sum(0))` defines a custom reduction with constructor-based initializer and `operator+=` combiner.
- `func_red()` tests class reduction inside `#pragma omp parallel private(result)`.
- `do_red()` and `do_red_extended()` test scalar reductions with `original(private)` for one and two reduction variables.
- FileCheck asserts generated globals such as `@.omp.reduction..internal_pivate_...`, outlined functions, reduction callbacks, combiner/initializer helpers, static scheduling calls, and reduction critical sections.

Dependencies/integration role:
- Depends on Clang OpenMP lowering to LLVM IR and the OpenMP runtime ABI: `__kmpc_global_thread_num`, `__kmpc_fork_call`, `__kmpc_for_static_init_*`, `__kmpc_reduce`, `__kmpc_critical`, barriers, and reduction finalization.
- Verifies interaction between C++ object semantics and OpenMP runtime hooks, especially constructor calls and combiner generation.
- The test is part of ABI-sensitive compiler coverage: it locks down emitted helper function shapes and reduction flow.

Risks:
- Extremely brittle against benign IR changes: symbol spelling, helper emission order, allocas, or runtime call sequencing can invalidate many checks.
- The generated global names contain the apparent typo `pivate`; the test codifies current output, so renaming/fixing that upstream would require mass updates.
- `reduction_func` bodies are checked as effectively empty, which may change if runtime list-passing or combiner lowering evolves.

Study notes:
- Clang lowers OpenMP `for` reductions into outlined functions with per-thread private accumulators, then explicit runtime-mediated combine/finalize steps.
- For class reductions, Clang emits helper functions `.omp_combiner.` and `.omp_initializer.` that map directly to `operator+=` and the declared initializer.
- `original(private)` here produces extra internal global storage and critical-section-based combine-back into the original variable, rather than a simple local scalar reduction pattern.
- Multi-reduction lowering in `do_red_extended()` is duplicated per variable: each reduction gets its own init/combine/barrier sequence.
