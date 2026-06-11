# Research: sources/llvm-project/clang/include/clang/Index/IndexingOptions.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Index/IndexingOptions.h`
- Purpose: configuration struct for the indexing subsystem.
- Important symbols/configuration: `SystemSymbolFilterKind`, booleans for function locals, implicit instantiations, macros, preprocessor macro indexing fallback, parameter/template indexing, end-of-TU deferral, and `ShouldTraverseDecl` for pruning traversal.
- Integration/risk/study notes: consumed by indexing action/consumer factories. The distinction between skipping traversal and still seeing references elsewhere is explicitly documented and important for performance-sensitive tooling.
