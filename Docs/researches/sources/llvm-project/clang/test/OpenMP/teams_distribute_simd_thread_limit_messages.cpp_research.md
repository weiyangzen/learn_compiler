# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_thread_limit_messages.cpp

Source group: `group-006012-47c974ceee24`
Grouped report: `Docs/researches/groups/group-006012-47c974ceee24_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_thread_limit_messages.cpp`
Purpose: diagnostic coverage for `thread_limit(...)` on `#pragma omp teams distribute simd` in C++11 mode.

Important symbols/configuration: the test is template-driven via `tmain<T, C>()`, using constant template parameter `C` as a valid clause argument and type parameter `T` as an invalid non-value. Cases cover missing parentheses, empty clauses, malformed trailing tokens, non-integral expressions (`char *`, `double`), duplicate `thread_limit` clauses, undeclared/incomplete-type names (`S1`), negative values, and ordinary arithmetic expressions (`argc + argc + z`) that should pass. `-10u` is intentionally accepted because it is an unsigned integral expression after usual conversions.

Dependencies: OpenMP parser/semantic analysis for `thread_limit`, C++ type checking for integral or unscoped enum expressions, template instantiation notes, and verifier matching.

Integration role: regression protection for clause validation on the composite `teams distribute simd` construct, particularly the numeric-expression checks specific to `thread_limit`.

Risks: accepted cases such as `-10u` depend on exact interpretation of the “strictly positive integer value” rule after integer conversion, so spec or implementation changes could flip expectations. The test does not probe runtime lowering; it is purely front-end semantics.

Study notes: the interesting edge is that `thread_limit` does not require an ICE here, only an integral expression with positive resulting value. That is why `argc + argc + z` is valid while pointer/double expressions are not.
