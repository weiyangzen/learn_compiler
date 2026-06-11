# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_messages.cpp

Source group: `group-006003-f7bf96d33c59`
Grouped report: `Docs/researches/groups/group-006003-f7bf96d33c59_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_messages.cpp`
Purpose: general parser/sema regression test for the bare `teams distribute parallel for simd` directive, including placement, extra tokens, region control-flow restrictions, default data-sharing, clause validity, and version-gated clause support.

Important symbols/configuration:
- `RUN:` lines cover OpenMP 4.5, 5.0, and 5.1 for both `-fopenmp` and `-fopenmp-simd`, with tags `omp45`, `omp50`, `omp51`, `omp5`.
- `xxx` ensures ordinary uninitialized-variable warnings still appear inside the directive.
- File-scope standalone `#pragma omp teams distribute parallel for simd` intentionally tests “unexpected directive” outside a valid enclosing context.
- `main` exercises bad statements after the pragma, extra trailing tokens, label/goto interactions, `break` and `return` bans, `default(none)`, misplaced attribute syntax, and invalid `copyin`.
- `test_nontemporal()` and trailing `order(...)` cases capture version-dependent clause parsing and duplication rules.

Dependencies:
- Clang pragma parser, OpenMP semantic checks, and standard `-verify` line-tagging for version-specific expectations.

Integration role:
- Acts as a catch-all diagnostic harness for directive-level behavior not isolated to one clause family.
- Particularly useful for validating differences between pre-5.0 and 5.x support for `nontemporal` and `order`.

Risks:
- Very wording-sensitive because many cases depend on parser recovery diagnostics like “extra tokens” or “expected ')'”.
- The `default(none)` expected-error text appears truncated/typoed in the source (`ariable`), so updates must preserve exact emitted text or the test fails.

Study notes:
- This file is a compact reference for what is illegal structurally in an OpenMP combined loop region: illegal jumps, returns, unsupported clauses, and version-gated clause syntax.
- The version tags make it easy to see feature rollout across OpenMP revisions.
