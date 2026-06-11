# Research: sources/llvm-project/clang/test/OpenMP/stripe_ast_print.cpp

Source group: `group-005917-82085aeab671`
Grouped report: `Docs/researches/groups/group-005917-82085aeab671_research.md`

## `sources/llvm-project/clang/test/OpenMP/stripe_ast_print.cpp`
Purpose: AST dump and pretty-print coverage for the OpenMP 6.0 `stripe` directive across standalone, nested, templated, and combined-directive uses. Important symbols/config: `body(...)`, `foo1`-`foo8`, template cases `foo6`/`foo7`, `sizes(...)` clauses, `-ast-dump`, `-ast-print`, PCH round-trip; `FileCheck` looks for `OMPStripeDirective`, `OMPSizesClause`, and reproduced pragma text. Dependencies: parser, AST nodes, pretty-printer, template instantiation, OpenMP version gating. Integration role: ensures stripe survives parsing/serialization and prints canonically in multiple contexts. Risks/study notes: template tests are important because size operands may be dependent names instead of literals.
