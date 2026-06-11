# Research: sources/llvm-project/clang/test/OpenMP/single_ast_print.cpp

Source group: `group-005914-bcae4cbcef39`
Grouped report: `Docs/researches/groups/group-005914-bcae4cbcef39_research.md`

## `sources/llvm-project/clang/test/OpenMP/single_ast_print.cpp`
- Purpose: AST-printer regression test for `#pragma omp single`, especially clause printing and normalization of member expressions in `firstprivate`/`copyprivate`.
- Important symbols: `SS` contains a normal member, bit-field, and reference member to test printing of `this->a`, `this->b`, and `this->c`; templated `SST<T>` repeats the member case in generic code; `tmain<T, N>` and `main()` cover `private`, `firstprivate`, `copyprivate`, `nowait`, and `allocate`.
- Dependencies/configuration: `-ast-print` output is validated with `FileCheck`; the same source is also compiled through a PCH roundtrip; both `-fopenmp` and `-fopenmp-simd` are exercised; file expects no diagnostics.
- Integration role: ensures the printed AST canonicalizes member references from `a`, `this->b`, and `(this)->c` into stable `this->...` forms and preserves clause ordering/spelling for `single` directives nested under `parallel`.
- Risks: AST-printer tests are formatting-sensitive, so benign changes in clause ordering or pretty-print normalization can fail checks without semantic regressions.
- Study notes: concise reference for how Clang prints OpenMP `single` constructs after semantic analysis, especially when original source uses mixed member-expression spellings.
