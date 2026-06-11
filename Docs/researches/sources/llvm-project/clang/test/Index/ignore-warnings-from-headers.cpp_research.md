# Research: sources/llvm-project/clang/test/Index/ignore-warnings-from-headers.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/ignore-warnings-from-headers.cpp`
Diagnostic-filtering test for included files. It includes a header that produces an unused-parameter warning, defines `g(int unusedInMainFile)`, and runs with `CINDEXTEST_IGNORE_NONERRORS_FROM_INCLUDED_FILES=1 -Wunused-parameter`; the check requires suppressing the header warning while keeping the main-file warning. Integration is diagnostic routing rather than AST indexing.
