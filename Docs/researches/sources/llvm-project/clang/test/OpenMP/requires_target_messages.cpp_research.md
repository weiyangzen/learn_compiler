# Research: sources/llvm-project/clang/test/OpenMP/requires_target_messages.cpp

Source group: `group-005909-fd2c2f8280d0`
Grouped report: `Docs/researches/groups/group-005909-fd2c2f8280d0_research.md`

## `sources/llvm-project/clang/test/OpenMP/requires_target_messages.cpp`
- Purpose: semantic test that target-affecting `requires` clauses cannot appear after a `target` region has already been encountered.
- Important configuration: default and OpenMP 99 runs; `foo2()` forces a prior `#pragma omp target`.
- Important symbols: `foo2()` and the subsequent `requires` directives for `unified_address`, `unified_shared_memory`, version-gated `reverse_offload`, and `dynamic_allocators`.
- Dependencies: Sema tracking of earlier `target` regions and clause-specific “must appear before target” rules.
- Integration role: complements the atomic-order messages test by covering directives whose meaning affects target offloading rather than atomic lowering.
- Risks covered: accepting too-late device-environment requirements, especially in TUs that already emitted target code.
- Study notes: `atomic_default_mem_order(seq_cst)` is intentionally allowed before the later errors; this separates atomic requirements from target-environment requirements.
