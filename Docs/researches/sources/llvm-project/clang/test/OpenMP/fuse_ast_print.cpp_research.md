# Research: sources/llvm-project/clang/test/OpenMP/fuse_ast_print.cpp

Source group: `group-005873-fee7c089cb14`
Grouped report: `Docs/researches/groups/group-005873-fee7c089cb14_research.md`

## `sources/llvm-project/clang/test/OpenMP/fuse_ast_print.cpp`
Purpose: AST dump and pretty-printer coverage for OpenMP 6.0 `#pragma omp fuse`.

Important symbols/configuration: `foo1`..`foo10` cover plain fuse blocks, nesting under `omp unroll`, template parameters in `partial(...)` and `looprange(...)`, C++ range-for participation, nested fuse regions, and template instantiations (`tfoo3`, `tfoo4`, `tfoo9`). Checks assert presence of `OMPFuseDirective`, `OMPLooprangeClause`, `OMPUnrollDirective`, and stable printed source after PCH round-trip.

Dependencies/integration role: validates parser/AST representation/unparsing for a new loop transformation directive.

Risks/study notes: purely structural; it does not validate legality or codegen. Useful for seeing what constructs Clang treats as members of a “loop sequence” for fuse.
