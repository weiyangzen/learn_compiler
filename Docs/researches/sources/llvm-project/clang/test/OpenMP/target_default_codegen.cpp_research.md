# Research: sources/llvm-project/clang/test/OpenMP/target_default_codegen.cpp

Source group: `group-005920-5abaedc9621c`
Grouped report: `Docs/researches/groups/group-005920-5abaedc9621c_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_default_codegen.cpp`
Purpose: comprehensive codegen regression for OpenMP 6.0 `default(...)` behavior on `target`, covering variable categories (`scalar`, `aggregate`, `pointer`), `shared`, `firstprivate`, and a combined `target teams distribute parallel for`.

Important symbols/configuration:
- Test functions:
  - `foo1`: `default(private: scalar)` on scalar `double`.
  - `foo2`: `default(private: aggregate)` on array.
  - `foo3`: `default(private: pointer)` on pointer.
  - `foo4`: mismatched category (`pointer`) on scalar, so normal implicit behavior applies.
  - `foo5`: `default(private)` treated as “all categories”.
  - `foo6`: `default(shared)` treated as equivalent to no `default`.
  - `foo7`: `default(firstprivate)` equivalent to defaultmap-style firstprivate lowering.
  - `foo8`: combined `target teams distribute parallel for default(firstprivate)`.
- RUN lines cover 64-bit/32-bit targets, PCH replay, and `-fopenmp-simd` fallback-to-host-only lowering.
- Checks validate `__tgt_target_kernel`, offload descriptor packing, fallback host outlined functions, and OpenMP runtime calls like `__kmpc_fork_teams` and static loop init/fini.

Dependencies/integration:
- This is the main integration point between OpenMP default-clause semantics and target offload ABI generation.
- Depends on Clang OpenMP lowering, `__tgt_target_kernel` argument packing, and host fallback outlined-function generation.

Risks:
- Very brittle: thousands of IR-shape assertions across two architectures and SIMD-only mode.
- Small refactors in capture representation, defaultmap lowering, or host fallback strategy can cascade into many failures.

Study notes:
- The file doubles as a behavioral matrix:
  - private scalar lowers as by-value/private temp handling.
  - private aggregate often materializes local aggregate copies.
  - `shared` is intentionally ignored for target default semantics here.
  - `firstprivate` copies host state into outlined host/device contexts.
- The SIMD-only checks are important: they show the same source reduces to ordinary host code with no offload runtime calls.
