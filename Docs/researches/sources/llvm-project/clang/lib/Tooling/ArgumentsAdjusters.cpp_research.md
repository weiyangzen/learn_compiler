# Research: sources/llvm-project/clang/lib/Tooling/ArgumentsAdjusters.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/Tooling/ArgumentsAdjusters.cpp`
Purpose: defines reusable command-line adjusters for tooling invocations. Important symbols: `getClangSyntaxOnlyAdjuster`, `getClangStripOutputAdjuster`, `getClangStripDependencyFileAdjuster`, `getInsertArgumentAdjuster`, `combineAdjusters`, `getStripPluginsAdjuster`, and helper `getDriverMode`. Dependencies/integration: these adjusters are composed by `ClangTool`, `CommonOptionsParser`, and `AllTUsExecution` to sanitize build commands for analysis/refactoring tools. Risks/study notes: several adjusters remove paired arguments and try to strip preceding `-Xclang` in some cases, but comments note this should be generalized. Dependency stripping differs between normal driver mode and MSVC `cl` mode.
