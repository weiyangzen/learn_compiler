# Research: sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_aligned_messages.cpp

Source group: `group-005857-5678e4698818`
Grouped report: `Docs/researches/groups/group-005857-5678e4698818_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_aligned_messages.cpp`
- Purpose: Diagnostic test for `aligned(...)` on `#pragma omp distribute parallel for simd`, including parser ambiguities around `:` versus `::`, type checking, and constant-expression validation.
- Important symbols/configuration: `struct B` with static `ib` and `bfoo()`; namespace `X::x`; globals `z`, `C1`, `C2`; helper functions `test_aligned_colons`, `test_template<L,T,N>`, `test_warn<LEN>`, `foomain<I,C>`; threadprivate `h`. `RUN:` uses C++11 with `-verify` for both `-fopenmp` and `-fopenmp-simd`.
- Dependencies: Parser recovery for nested-name-specifiers plus OpenMP semantic checks for aligned-clause operands and alignment expressions.
- Integration role: Covers most aligned-clause edge cases: missing parentheses, bad variable lists, pointer/array/reference-to-pointer requirement, strictly positive alignment requirement, non-power-of-two warnings, dependent-template instantiation failures, and unusual dependent parsing such as `foomain<int*, char>`.
- Risks: Some cases intentionally rely on warnings rather than errors, so policy changes in diagnostic severity could break expectations. The `FIXME` comment around `*argc` shows one path is deliberately awkward and may be sensitive to parser or template changes.
- Study notes: `aligned(var:expr)` requires `var` to be pointer/array-like and `expr` to be an integral constant expression. `aligned(B::ib:B:bfoo())` and `aligned(z:B:bfoo())` specifically test colon parsing recovery. `aligned(f:j)` checks that a reference-backed value is rejected when it is not a constant expression. `test_warn<0>()` turns a template parameter into a zero-alignment error at instantiation time.
