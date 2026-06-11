# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_thread_limit_messages.cpp

Source group: `group-005963-f9330ef1ecf0`
Grouped report: `Docs/researches/groups/group-005963-f9330ef1ecf0_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_thread_limit_messages.cpp`
Purpose: semantic/parser coverage for `thread_limit` on `target teams distribute parallel for simd`, restricted to C++11 mode.

Important symbols/configuration: template non-type parameter `C` provides a valid compile-time value; `T` and `S1` are used for bad lookup; `argc`, `z`, and `a[1]/a[2]` exercise valid arithmetic and invalid pointer-typed expressions. Expected warnings also check parse recovery from extra `)` tokens.

Dependencies/integration role: validates OpenMP clause parsing, integral-type enforcement, positivity checking, and duplicate `thread_limit` rejection in both templated and non-templated uses. The `-fopenmp-simd` run ensures the same diagnostics exist in simd-only mode.

Risks/study notes: `thread_limit(-10u)` is intentionally accepted here, showing the test is checking “strictly positive after type rules” rather than banning syntactic negatives wholesale. This file is mainly about semantic acceptance/rejection, not codegen.
