# Research: sources/llvm-project/clang/test/OpenMP/interchange_ast_print.cpp

Source group: `group-005874-6d14e406cbfd`
Grouped report: `Docs/researches/groups/group-005874-6d14e406cbfd_research.md`

## `sources/llvm-project/clang/test/OpenMP/interchange_ast_print.cpp`
Purpose: Clang regression test for OpenMP 6.0 `#pragma omp interchange`, validating three things visible in this file: parsing with no diagnostics, AST shape via `-ast-dump`/`-ast-dump-all`, and source regeneration via `-ast-print`. It also verifies PCH serialization/deserialization preserves the directive and clause structure.

Important configuration:
- All `RUN:` lines use `%clang_cc1`, `-std=c++20`, `-fopenmp`, and `-fopenmp-version=60`, so this is explicitly testing Clang frontend support for the OpenMP 6.0 form of `interchange`.
- `-verify` with `expected-no-diagnostics` makes this a compile-acceptance test.
- `FileCheck` prefixes split AST checks (`DUMP`) from pretty-printer checks (`PRINT`).
- The `HEADER` guard allows the same source to be compiled directly and via `-include-pch %t` without duplicate definitions during the round-trip test.

Important symbols and cases:
- `extern "C" void body(...);` is a placeholder sink so loop bodies stay trivial and type-flexible across all examples.
- `foo1` tests a basic `OMPInterchangeDirective` on two ordinary `for` loops.
- `foo2` adds `permutation(2,3,1)` and checks the AST contains an `OMPPermutationClause` with constant-expression operands.
- `foo3` places `interchange` under `#pragma omp for collapse(3)` to verify nesting with `OMPForDirective` and `OMPCollapseClause`.
- `foo4` moves `interchange permutation(1)` inside the outer loop of a collapsed OpenMP `for`, checking partial-loop-nest usage.
- `foo5` is a function template using dependent expressions in `permutation(P + 1, 2 - P)`, ensuring the AST retains template-dependent binary operators before/through instantiation; `tfoo5` forces concrete instantiations.
- `foo6` combines `interchange` with `#pragma omp tile sizes(Tile)` inside a template; `tfoo6` instantiates it.
- `foo7` and `foo8` test mixed loop kinds, specifically `CXXForRangeStmt` with ordinary `ForStmt`, in both nest orders.

Dependencies and integration role:
- Depends on Clang test harness conventions: `%clang_cc1`, `FileCheck`, `-verify`, and PCH support.
- Exercises Clang frontend components tied to OpenMP parsing, AST node construction (`OMPInterchangeDirective`, `OMPPermutationClause`, `OMPTileDirective`), AST serialization, and unparser/pretty-printer output.
- Serves as a targeted regression guard for directive spelling, clause preservation, AST node ordering, and pretty-printed formatting.

Risks:
- Highly format-sensitive: `PRINT` and `DUMP-NEXT` assertions can fail from intentional AST/printer refactors even if semantics remain correct.
- Template-dependent checks in `foo5` are useful, but they only validate visible AST text patterns, not semantic legality beyond successful frontend acceptance.
- Range-for coverage (`foo7`/`foo8`) broadens loop-form testing, but this file still samples only a few nesting/placement combinations.

Study notes:
- The test distinguishes constant clause operands (`foo2`, `foo4`) from dependent operands (`foo5`), which is useful when tracing how Clang models OpenMP clauses before instantiation.
- `foo3` vs. `foo4` shows two integration points: `interchange` wrapping a full collapsed nest versus appearing deeper inside an already-collapsed construct.
- The PCH round-trip lines are important: this is not only a parser/printer test, but also an AST persistence test for new OpenMP directive nodes.
