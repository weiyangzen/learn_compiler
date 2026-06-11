# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_aligned_messages.cpp

Source group: `group-005999-9edf098ac41d`
Grouped report: `Docs/researches/groups/group-005999-9edf098ac41d_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_aligned_messages.cpp`

Purpose: parser and semantic diagnostic coverage for `aligned(...)` on `#pragma omp teams distribute parallel for simd`, including nested-name parsing, alignment expression validation, and type restrictions.

Important symbols/configuration:
- `// RUN:` compiles as C++11 with `%clang_cc1 -verify` under both `-fopenmp` and `-fopenmp-simd`.
- Early declarations are designed to trigger parsing ambiguities:
  - `struct B` with static member `ib` and `constexpr bfoo()`.
  - namespace-qualified `X::x`, global `::z`, and local pointer `B`.
- Templates drive constant-expression cases:
  - `test_template<L, T, N>` checks dependent alignment values and invalid subject types.
  - `test_warn<LEN>` checks zero/non-positive template arguments.
  - `foomain<I, C>` broadens coverage to dependent `argc`, `argv`, and reference-based alignment expressions.

Dependencies:
- Depends on Clang OpenMP parsing for `aligned(list[:alignment])`, especially interaction with C++ scope operators `::`.
- Depends on constant-expression evaluation and type classification for pointers, arrays, references, incomplete types, and ordinary scalars.

Integration role:
- Covers parser recovery for missing `(`, `)`, empty lists, bad commas, and mistaken `:` inside nested-name specifiers.
- Covers semantic rules:
  - aligned subject must be array/pointer/reference-to-array/reference-to-pointer,
  - alignment must be an integral constant expression,
  - alignment must be strictly positive,
  - non-power-of-two alignment is warned and ignored.
- Mixes template and non-template cases so both dependent and non-dependent diagnostics are exercised.

Risks:
- Several diagnostics are parser-sensitive, especially the `unexpected ':' in nested name specifier; did you mean '::'` cases.
- The file intentionally mixes variables named `B` with type `B`; parser or name-lookup changes could shift which error fires first.
- The comment `// FIXME: Should argc really be a pointer?` indicates one case documents current behavior rather than a firmly desired end state.

Study notes:
- This file is the strongest reference in this subset for the difference between clause-list parsing errors and post-lookup subject/alignment validation.
- `aligned(f:j)` is a good example of note chaining: the reference `j` is rejected because its initializer is not a constant expression.
- Accepted cases are sparse but important: plain pointer variables and pointer references are allowed; scalars, objects, and incomplete objects are not.
