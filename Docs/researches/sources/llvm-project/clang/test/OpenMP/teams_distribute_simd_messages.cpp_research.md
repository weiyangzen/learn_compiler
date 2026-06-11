# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_messages.cpp

Source group: `group-006011-ce5ce9371c37`
Grouped report: `Docs/researches/groups/group-006011-ce5ce9371c37_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_messages.cpp`
Purpose: negative diagnostics coverage for `#pragma omp teams distribute simd`, mostly when nested under `#pragma omp target`, across OpenMP 4.5, 5.0, 5.1, and `-fopenmp-simd`.

Important symbols/configuration: `xxx` checks that normal C++ uninitialized-use warnings still surface inside the OpenMP region; `pvt` is `threadprivate` and later used to reject `copyin`; `main`, `test_ordered`, and `test_nontemporal` exercise parser and semantic failures for extra tokens, undeclared identifiers/labels, illegal `break`/`return`, `default(none)` data-sharing enforcement, invalid attributes placement, and version-gated `nontemporal`/`order` clause behavior. The `// RUN:` lines drive `clang_cc1` with `-verify` label sets like `expected`, `omp45`, `omp50`, `omp51`.

Dependencies/integration role: this is a Clang regression test using the `verify` harness, so it depends on exact diagnostic emission from OpenMP parsing/semantic analysis rather than runtime behavior. It anchors combined-directive validation for `target + teams distribute simd`.

Risks: highly brittle to wording and line shifts because many checks are tied to exact messages and `@+N` offsets. Version-split expectations mean any diagnostic unification across OpenMP versions can break this file broadly.

Study notes: the file is useful as a compact catalog of what this combined directive forbids: invalid control flow across the region, illegal clause reuse, clause availability changes by OpenMP version, and parser recovery for malformed pragmas.
