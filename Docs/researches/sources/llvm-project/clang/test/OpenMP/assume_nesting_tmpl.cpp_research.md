# Research: sources/llvm-project/clang/test/OpenMP/assume_nesting_tmpl.cpp

Source group: `group-005843-0124c125f944`
Grouped report: `Docs/researches/groups/group-005843-0124c125f944_research.md`

## `sources/llvm-project/clang/test/OpenMP/assume_nesting_tmpl.cpp`
- Purpose: template variant of the nesting test, extending coverage to dependent expressions and OpenMP 6.0-only clauses.
- Configuration: `-fopenmp -fopenmp-version=60 -std=c++11 -ast-print`; instantiated via `foo<5>()` in `main()` so dependent assumes are exercised through specialization.
- Important symbols: function template `foo<int N>()`, dependent clause `holds(1==N)`, added `no_openmp_constructs`, and nested `target`/`assume` combinations.
- Dependencies: same parser/printer pipeline as the non-template test, plus template instantiation and OpenMP 6.0 clause availability.
- Integration role: ensures AST printing preserves assumptions both in primary templates and after an actual instantiation path exists.
- Risks: only one instantiation (`N=5`) is forced, so broader dependent-expression edge cases are not covered.
- Study notes: this file distinguishes `no_openmp_routines` from `no_openmp_constructs`, which matters for parser coverage of the OpenMP 6.0 clause set.
