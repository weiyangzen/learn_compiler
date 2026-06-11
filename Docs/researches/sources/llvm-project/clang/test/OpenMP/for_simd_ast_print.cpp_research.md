# Research: sources/llvm-project/clang/test/OpenMP/for_simd_ast_print.cpp

Source group: `group-005872-e7e3e4943a18`
Grouped report: `Docs/researches/groups/group-005872-e7e3e4943a18_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_simd_ast_print.cpp`
Purpose: AST printer regression for `omp for simd` clauses across OpenMP 4.5/5.0/5.1/5.2/6.0 syntax evolution.

Important symbols/configuration: extensive `RUN:` matrix checks `-ast-print` output under both `-fopenmp` and `-fopenmp-simd`, with PCH replay. Preprocessor switches `OMP5`, `OMP51`, `OMP52` drive source variants. `CHECK` prefixes verify canonical pretty-printing, especially `linear(...: step(...))`, `if(simd: ...)`, `order(...)`, and qualified member references like `this->S1::a`.

Dependencies: AST printer, OpenMP clause AST construction, template/member lookup, and version-specific pretty-print normalization. Classes `S7`, `S8`, `S`, and `S2<LEN>` generate representative clause combinations.

Integration role: ensures source round-tripping from AST uses canonical, spec-appropriate syntax regardless of input form. It also checks that inherited/member names are printed with resolved qualification rather than original shorthand.

Risks: AST-print tests are sensitive to formatting changes, whitespace, keyword spelling, and canonicalization policy. Because the same source is validated under multiple OpenMP versions, printer behavior must stay version-aware.

Study notes: this file is best read as a printer-normalization suite, not a semantic suite. The interesting cases are where source syntax differs from printed syntax, especially older `linear(lin : -5)` becoming printed as `linear(lin: step(-5))`.
