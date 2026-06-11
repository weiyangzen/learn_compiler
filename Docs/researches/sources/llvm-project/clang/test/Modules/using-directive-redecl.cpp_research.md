# Research: sources/llvm-project/clang/test/Modules/using-directive-redecl.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/using-directive-redecl.cpp`
- Purpose: regression test for repeated `using namespace` directives across submodules under local submodule visibility.
- Important symbols/configuration: module `M.TDFNodes` defines `Detail::TDF::TLoopManager` and `Internal::TDF` imports it via `using namespace`; module `M.TDFInterface` repeats the directive after importing `M.TDFNodes`; final TU imports `M.TDFNodes` and names `TLoopManager`.
- Dependencies/integration: inline modules only.
- Risks/study notes: confirms redeclaration merging of using-directives does not hide names or create duplicate-import issues.
