# Research: sources/llvm-project/clang/test/OpenMP/default_firstprivate_ast_print.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/default_firstprivate_ast_print.cpp`
- Purpose: AST print/dump coverage for `default(firstprivate)` and the implicit capture rules it induces.
- Important symbols/config: template method `SomeKernel::apply`, scalar/local cases in `foo`, aggregate/static-member cases in `bar`, and member-function nesting in `A::foo/bar`; checks printed `this->` rewriting and implicit `OMPFirstprivateClause` nodes.
- Dependencies/integration: printer/dumper plus PCH replay.
- Risks/study notes: highlights that member access under `default(firstprivate)` often materializes as captures of fields through `this`, and nested regions preserve explicit `private(z)` while still implicitly firstprivatizing others.
