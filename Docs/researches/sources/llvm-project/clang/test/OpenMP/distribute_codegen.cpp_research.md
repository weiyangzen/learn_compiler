# Research: sources/llvm-project/clang/test/OpenMP/distribute_codegen.cpp

Source group: `group-005850-50f7409d302d`
Grouped report: `Docs/researches/groups/group-005850-50f7409d302d_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_codegen.cpp`
- Purpose: regression test for Clang OpenMP `distribute` lowering, especially `target` + `teams` + `distribute`, host fallback paths, target-device entry wrappers, and `-fopenmp-simd` behavior that must not emit OpenMP runtime/offload calls.
- Important symbols/configuration: source kernels `without_schedule_clause`, `static_not_chunked`, `static_chunked`, `test_precond`, and template `ftemplate`; check prefixes `CHECK1`, `CHECK3`, `CHECK17`, `CHECK19`; targets are `powerpc64le` and `i386`; both OpenMP 4.5-explicit and default OpenMP modes are exercised; PCH round-trips are included.
- Visible lowering contracts:
  - Host code builds offload argument tables and calls `__tgt_target_kernel`, with fallback to host outlined functions on nonzero return.
  - Team regions are outlined via `__kmpc_fork_teams`.
  - Distributed loop scheduling uses `__kmpc_for_static_init_4` for signed loops and `__kmpc_for_static_init_4u` for unsigned/chunked cases.
  - `test_precond` checks generated precondition guards for noncanonical loop start types (`char`) and loop trip-count materialization.
  - `ftemplate` checks template instantiation plus scalar capture of a chunk expression (`aa`) into the offload context.
- Dependencies: Clang driver test substitutions (`%clang_cc1`, `%t`), LLVM `FileCheck`, generated IR naming conventions from `update_cc_test_checks.py`, and OpenMP runtime ABI entrypoints (`__tgt_*`, `__kmpc_*`).
- Integration role: this is a high-value ABI/lowering test for `CGOpenMPRuntime`/OpenMP codegen. It validates host/device context packing, pointer alignment differences between 64-bit and 32-bit triples, signed vs unsigned loop math, and the “no runtime emission” contract for `-fopenmp-simd`.
- Risks: very brittle to benign IR changes. The checks pin line-derived region IDs, stack layouts, struct field stores, exact loop-normalization arithmetic, intrinsic choice, and target-specific alignment. Any refactor in OpenMP lowering, offload argument ABI, or FileCheck-generated naming can break it without a semantic regression.
- Study notes: focus on the contrast between host entry functions and target-device wrappers, and on how each source loop shape becomes a normalized trip-count space plus reconstructed induction variable.
