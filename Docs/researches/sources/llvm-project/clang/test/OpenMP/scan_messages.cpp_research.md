# Research: sources/llvm-project/clang/test/OpenMP/scan_messages.cpp

Source group: `group-005910-dd26ea4ff95e`
Grouped report: `Docs/researches/groups/group-005910-dd26ea4ff95e_research.md`

## `sources/llvm-project/clang/test/OpenMP/scan_messages.cpp`
- Purpose: extensive negative-semantics test suite for `#pragma omp scan`.
- Important symbols/configuration: template `tfoobar` plus concrete `foobar` exercise diagnostics in dependent and non-dependent contexts. `RUN:` lines cover `-fopenmp`, `-fopenmp-simd`, and explicit `-fopenmp-version=60`, with high error limit to accumulate many diagnostics.
- Dependencies: Clang OpenMP parser/sema, template instantiation diagnostics, array-section analysis.
- Integration role: codifies rules that `omp scan` must appear exactly once in the enclosing loop body, cannot be an immediate substatement of `if`/`while`/`do`/`switch`/`for`, must carry exactly one of `inclusive` or `exclusive`, and must reference inscan reduction items from the parent directive.
- Risks: very coupled to exact diagnostic phrasing and to the parser’s notion of “orphaned” directives. Because both template and non-template paths are checked, wording drift can cascade into many failures.
- Study notes: this is the best file for semantic constraints. It also covers array-section edge cases like `ptr[0:]` and `ub[:]`, showing scan clause items use normal OpenMP array-section rules.
