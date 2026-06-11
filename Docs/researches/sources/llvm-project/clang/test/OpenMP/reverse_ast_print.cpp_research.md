# Research: sources/llvm-project/clang/test/OpenMP/reverse_ast_print.cpp

Source group: `group-005909-fd2c2f8280d0`
Grouped report: `Docs/researches/groups/group-005909-fd2c2f8280d0_research.md`

## `sources/llvm-project/clang/test/OpenMP/reverse_ast_print.cpp`
- Purpose: parser/AST/pretty-printer coverage for the OpenMP 6.0 `#pragma omp reverse` directive.
- Important configuration: syntax-only verification, AST dump, AST print, and PCH round-trip, all with `-fopenmp-version=60`.
- Important symbols: placeholder variadic `body(...)`; functions `foo1`..`foo7`; template `foo6<T, Step>` and instantiation `tfoo6()`.
- Dependencies: OpenMP 6.0 parsing, AST node `OMPReverseDirective`, AST dump formatting, and pretty-printer support for standard `for` loops, nested loops under `omp for collapse(2)`, templates, and range-for loops.
- Integration role: demonstrates where `omp reverse` may appear: standalone before a loop, nested inside `omp for`, around collapsed nests, inside templates, and on C++ range-for. The `DUMP` checks ensure a dedicated AST node is created, not just preserved as raw text.
- Risks covered: missing AST node creation, printer dropping/reordering the directive, incorrect interaction with `collapse`, or failure on template/range-for forms.
- Study notes: this is an AST-facing feature test, not a codegen test. The combination of dump and print assertions makes it useful for understanding the front-end representation of the new directive.
