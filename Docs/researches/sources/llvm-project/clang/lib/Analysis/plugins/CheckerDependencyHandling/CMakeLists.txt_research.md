# Research: sources/llvm-project/clang/lib/Analysis/plugins/CheckerDependencyHandling/CMakeLists.txt

Source group: `group-004850-8a4d83f79201`
Grouped report: `Docs/researches/groups/group-004850-8a4d83f79201_research.md`

## `sources/llvm-project/clang/lib/Analysis/plugins/CheckerDependencyHandling/CMakeLists.txt`
Build recipe for the dependency-handling analyzer plugin example.

Important configuration:
- `LLVM_LINK_COMPONENTS` only includes `Support`.
- Exports symbols from `CheckerDependencyHandlingAnalyzerPlugin.exports`.
- Builds a `MODULE`/`BUILDTREE_ONLY` library from `CheckerDependencyHandling.cpp`.
- Links against `clangAnalysis`, `clangAST`, `clangStaticAnalyzerCore`, `clangStaticAnalyzerFrontend`.

Integration role:
- Produces a loadable analyzer plugin used by tests.

Risk/study note:
- Plugin ABI/export correctness depends on the `.exports` file and analyzer API compatibility.
